Welcome to the azuredevops wiki!
```
dotnet new webapp -o dirname
dotnet publish -o publish-dir-name

cd publish
Compress-Archive . publish.zip
az group create --resource-group az-group-rg --location eastus2
az appservice plan create -g az-group-rg -n az-basu-plan   [basic plan by default]
az webapp create -g az-group-rg -p az-basu-plan -n azure-app-vscode
az webapp deployment source config-zip --src ./publish.zip -n azure-app-vscode -g az-group-rg

```
