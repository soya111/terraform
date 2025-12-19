# Bootstrap

GitHub Actions用のOIDC設定。

## Setup

```bash
cd bootstrap
terraform init
terraform apply
```

OutputされたARNをGitHub Secretsに`AWS_ROLE_ARN`として追加。
