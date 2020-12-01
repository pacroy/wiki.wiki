# Upload SSH key
```sh
az keyvault secret set --vault-name $vault_name --name $secret_name --file id_rsa --encoding ascii
```

# Download SSH key
```sh
az keyvault secret download --vault-name $vault_name --name $secret_name --file id_rsa
```
# References
- [Storing your Private SSH key in Azure Key Vault | Azure Findings](https://itprovssoftware.wordpress.com/2018/03/18/storing-your-private-ssh-key-in-azure-key-vault/)