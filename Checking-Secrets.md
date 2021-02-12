Taken from the upstream [documentation](https://docs.opendev.org/opendev/system-config/latest/zuul.html#secrets), we can check a secret with:

`cat ciphertext.txt | sed 's/^ *//' | base64 -d | sudo openssl rsautl -decrypt -oaep -inkey /var/lib/zuul/keys/secrets/project/github-git/openstack-charmers/zosci-config/0.pem`

where cophertext.txt is populated by the value of [an encrypted secret](https://github.com/ChrisMacNaughton/zosci-config/blob/3f7406f9ee4bf07bb6491a6ce66257ab0de453a1/zuul.d/secrets.yaml#L7) without the yaml bits, and without the header (`!encrypted/pkcs1-oaep`).