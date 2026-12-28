# UFW Firewall Rules and Verification Notes

## Example lab policy
The following is a documented example of a basic Ubuntu lab policy. Confirm the actual commands and output from the lab machine before treating a screenshot as evidence.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Permit SSH before enabling UFW if remote administration is required.
sudo ufw allow OpenSSH

# Permit web traffic when a web service is required.
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Deny a selected test port.
sudo ufw deny 8080/tcp

sudo ufw enable
sudo ufw status verbose
sudo ufw status numbered
```

## Verification
- Confirm the rule list with `sudo ufw status numbered`.
- Confirm a service is listening with `sudo ss -ltnp`.
- Test allowed and denied ports from a separate authorised client.
- Record the exact client command, target address, port, timestamp and observed result.
- A denied connection may time out or be rejected, depending on firewall behaviour and the test path.

## Safety
Do not enable UFW on a remote server until the required SSH port has been allowed. Keep console or recovery access available.
