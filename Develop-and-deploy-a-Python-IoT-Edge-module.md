Development of IoT Edge modules in python using visual studio code. Prerequisites:

- An active azure IoT Hub service. Check how to create [here]()
- A device running Azure IoT Edge. Check how to configure your device [here]()
- A Docker Hub repository (free of charge), but Azure Container Registry can be used as well.
- Visual Studio Code with Azure IoT Tools extension.
- Docker CE

## Create an IoT Edge module project

1. In VS Code, select View > Command Palette and write `Azure:Sign in`
2. Open the command palette and enter `AzureIoT Edge: New IoT Edge solution`. Then follow the prompts and provide:
- Folder location for the solution files
- Solution name
- module template (choose python module)
- Module name
- Docker Image repository for the module (replace localhost:5000 with the Docker Hub repository, leave the module name after the '/'. Ex: `pythonmodule/mymodule`)

3. In the VS Code explorer open the `.env` file and update the fields with he username and password values of your docker hub account. Save the `.env` file.
4. Open the command palette and enter `Azure IoT Edge: Set Default Target Platform for Edge Solution` (For raspberry 3b+ 