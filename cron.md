Use `/etc/crontab` for system-wide cron jobs that must run across all users or require specifying a username explicitly in the schedule line. [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/)

Run `crontab -e` for personal user-specific jobs that only affect your account, as it edits the individual crontab file in `/var/spool/cron/crontabs` without needing root access. [ubuntu-mate](https://ubuntu-mate.community/t/wrong-file-owner-etc-crontab/25702)

Choose `sudo crontab -e` for root-owned jobs needing elevated privileges system-wide, keeping them separate from general user crontabs while avoiding direct edits to `/etc/crontab`. [reddit](https://www.reddit.com/r/lightningnetwork/comments/1d09bfb/trying_to_setup_a_command_in_crontab_with_sudo/)

## Key Differences

| Method          | Scope          | Requires Root? | Format Includes Username? | Best For                  |
|-----------------|----------------|---------------|---------------------------|---------------------------|
| `/etc/crontab` | System-wide   | Yes           | Yes                       | Global system tasks  [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/) |
| `crontab -e`   | Current user  | No            | No                        | Personal scripts  [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/) |
| `sudo crontab -e` | Root user  | Yes           | No                        | Privileged user jobs  [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/) |

## Usage Notes
- `/etc/crontab` and `/etc/cron.d/` files need a sixth field for the username (e.g., `* * * * * root command`), unlike user crontabs. [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/)
- Always verify jobs with `crontab -l` or `sudo crontab -l -u root`. [linode](https://www.linode.com/docs/guides/how-to-list-cron-jobs/)
- Avoid editing `/etc/crontab` directly as a user; use the editor commands for safety. [ubuntu-mate](https://ubuntu-mate.community/t/wrong-file-owner-etc-crontab/25702)

# Cron log file at
`/var/log/syslog`

