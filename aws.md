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

# Restore volume from AMI

1. Stop the EC2 instance: Go to Instances, select your instance, and click Instance state > Stop instance (you cannot swap a root volume while it is running). Note the instance's Availability Zone (e.g., us-east-1a).
2. Create a volume from the snapshot:
   • Go to Elastic Block Store > Snapshots and find the snapshot created by your AMI (check the description or timestamp).
   • Select it, click Actions > Create volume from snapshot, and make sure you pick the exact same Availability Zone as your EC2 instance.
3. Detach the corrupted root volume:
   • Go to Elastic Block Store > Volumes, find the broken root volume attached to your stopped instance, and note its Device name (usually /dev/sda1 on Ubuntu AMIs).
   • Select it and click Actions > Detach volume.
4. Attach the restored volume:
   • Select your newly created volume from Step 2 and click Actions > Attach volume.
   • Choose your EC2 instance and enter the exact same Device name (/dev/sda1).
5. Start the instance: Go back to Instances and start your server. Once you confirm everything boots properly, delete the old corrupted EBS volume so you aren't paying for both.

### Expanding the volume

After making the volume larger, check current size
```
df -h /
lsblk
```

Extend the partition & file system
```
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/nvme0n1p1

# confirm
df -h /
```