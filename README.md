# ac.env
Plateforme académique
# Dans ton dépôt GitHub, à la racine
mkdir .devcontainer
// .devcontainer/devcontainer.json
{
  "name": "Plateforme Django",
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "postCreateCommand": "pip install -r requirements.txt",
  "forwardPorts": [8000]
}
