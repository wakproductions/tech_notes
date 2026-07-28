## Credentials

Default configuration file is `~/.aws/credentials` and `~/.aws/config`

An alternative config file can be specified with envar `AWS_CONFIG_FILE`.

credentials file format (for things that should be kept secret):
```
[default]
aws_access_key_id=AKIAIOSFODNN7EXAMPLE
aws_secret_access_key=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

config file format (for settings that don't necessarily need to be kept secured):
```
[default]
region=us-west-2
output=json
```

To edit these files:
`$ aws configure set <credential_name> <value> --profile <profile_name>`

To use for one-time:
`AWS_ACCESS_KEY_ID=abcd <command>`

### Checking the IAM user name of the current profile

`aws sts get-caller-identity`
`aws sts get-caller-identity --profile falcon`

### Switching AWS profile from the default

`export AWS_PROFILE="profile-name"`

### Selecting AWS Profile for commands

When you don't specify a profile, aws will use the `[default]` profile.

`aws ecr get-login-password --region [AWS_REGION] --profile [AWS_PROFILE] | docker login --username AWS --password-stdin [AWS_ACCOUNT_ID].dkr.ecr.[AWS_REGION].amazonaws.com`

You can also set the current AWS profile via environment variable:

`AWS_PROFILE="myProfile"`

