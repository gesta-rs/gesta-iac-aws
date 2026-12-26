# gesta-iac-aws

AWS for [gesta](https://gesta-rs.github.io/gesta/)'s infrastructure as code:

- `AwsKms` seals a stage's state under a KMS key, so CI opens it with a short-lived identity and no
  stored key.
- `AwsSecretsManager` reads a program's secrets from AWS Secrets Manager.

```toml
[dependencies]
gesta-iac-aws = "0.2"
```

| `gesta-iac-aws` | `gesta-iac` |
|---|---|
| 0.2 | 0.4 |
| 0.1 | 0.3 |

It does not use AWS's SDK. It sends three kinds of request, and signs them itself.

## Seal a stage with a KMS key

```rust
use gesta_iac::StageId;
use gesta_iac::seal::KeyWrapper;
use gesta_iac_aws::AwsKms;

fn keys(stage: &StageId) -> Vec<Box<dyn KeyWrapper>> {
    vec![AwsKms::new(format!("alias/gesta-{}", stage.stage())).region("eu-west-1").into()]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(keys(&stage)[0].describe(), "AWS KMS key alias/gesta-prod");
```

Give the function to your runner: `Runner::new("shop").key_wrappers(keys)`. `AwsKms::new` takes a key
id, a key ARN, an alias or an alias ARN. The key must be symmetric.

[Key services](https://gesta-rs.github.io/gesta/infrastructure/key-services/) says how to seal a
stage with it, and why to keep a key of your own beside it.

### Permissions

Opening a stage needs `kms:Decrypt` on the key. Sealing one, `state rekey` and a rotation need
`kms:Encrypt` as well. Each request carries the encryption context `gesta:stack` and `gesta:stage`, so
a policy can limit a role to one stage:

```json
{
  "Effect": "Allow",
  "Action": ["kms:Encrypt", "kms:Decrypt"],
  "Resource": "arn:aws:kms:eu-west-1:111122223333:key/1234abcd-12ab-34cd-56ef-1234567890ab",
  "Condition": { "StringEquals": { "kms:EncryptionContext:gesta:stage": "prod" } }
}
```

## Read secrets from Secrets Manager

```rust
use gesta_iac::StageId;
use gesta_iac::secrets::SecretSource;
use gesta_iac_aws::AwsSecretsManager;

fn sources(stage: &StageId) -> Vec<Box<dyn SecretSource>> {
    vec![
        AwsSecretsManager::new(format!("shop/{}", stage.stage())).into(),
        AwsSecretsManager::plain("STRIPE_KEY", "billing/stripe").into(),
    ]
}

let stage = StageId::new("shop", "prod").unwrap();
assert_eq!(sources(&stage)[0].describe(), "AWS Secrets Manager shop/prod");
```

Give the function to your runner: `Runner::new("shop").secrets(sources)`. Each source reads one
secret, by name or ARN, once, when the run starts.

- `AwsSecretsManager::new(secret)` reads a JSON object, as the console's key/value editor stores one.
  Each member is a secret. A member that is not a string is read as its JSON text (`3306`, `true`).
  An object, a list or `null` is not a secret, and the next source is asked.
- `AwsSecretsManager::plain(key, secret)` reads a secret whose whole text is the value of `key`.

It needs `secretsmanager:GetSecretValue`, and `kms:Decrypt` if the secret has a key of its own. A
secret that does not exist, a refused credential or an answer that cannot be read fails the run.

## Region and credentials

The region is the program's (`.region("eu-west-1")`), else the one in the ARN it names, else
`AWS_REGION`, else `AWS_DEFAULT_REGION`.

Every variable is looked up in the run's
[secret sources](https://gesta-rs.github.io/gesta/infrastructure/secrets/), the environment first. The
first row whose variables are all set is used:

| Credentials | From |
|---|---|
| Access keys | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` when they are temporary |
| A role | `AWS_ROLE_ARN` and an OIDC token: `AWS_WEB_IDENTITY_TOKEN`, else the file `AWS_WEB_IDENTITY_TOKEN_FILE` names, else GitHub Actions' |

`AWS_ROLE_SESSION_NAME` names the role's session (default: `gesta`). Profiles, config files and
instance metadata are not read. On a laptop signed in with SSO, export the keys first:

```bash
eval "$(aws configure export-credentials --format env)"
```

`AWS_ENDPOINT_URL_KMS`, `AWS_ENDPOINT_URL_SECRETS_MANAGER` and `AWS_ENDPOINT_URL_STS`, else
`AWS_ENDPOINT_URL`, replace a service's address.

### In GitHub Actions

A job with `id-token: write` gets an OIDC token that says which repository and branch it runs for. AWS
trades it for the role's credentials, so the repository stores no secret:

```yaml
permissions:
  contents: read
  id-token: write
env:
  AWS_REGION: eu-west-1
  AWS_ROLE_ARN: arn:aws:iam::111122223333:role/shop-deploy
steps:
  - uses: actions/checkout@v4
  - run: cargo run -p shop-infra -- deploy --stage prod --yes
```

Limit the role's trust policy to the repository and the branch.

## Tests

`cargo test` runs against a fake AWS on localhost. Two suites are opt-in, and their first lines say what
they need: `tests/live.rs` runs against AWS itself, `tests/emulator.rs` against an emulator.

## Licence

MIT or Apache-2.0, at your option.
