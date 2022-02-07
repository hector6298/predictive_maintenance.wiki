Development of IoT Edge modules in python using visual studio code. Prerequisites:

- An active azure IoT Hub service. Check how to create [here]()
- A device running Azure IoT Edge. Check how to configure your device [here]()
- A Docker Hub repository (free of charge), but Azure Container Registry can be used as well.
- Visual Studio Code with Azure IoT Tools extension.
- Docker CE

## IoT Edge module project

1. In VS Code, select View > Command Palette and write `Azure:Sign in`
2. Open the command palette and enter `AzureIoT Edge: New IoT Edge solution`. Then follow the prompts and provide:
- Folder location for the solution files
- Solution name
- module template (choose python module)
- Module name
- Docker Image repository for the module (replace localhost:5000 with the Docker Hub repository, leave the module name after the '/'. Ex: `pythonmodule/mymodule`)

3. In the VS Code explorer open the `.env` file and update the fields with he username and password values of your docker hub account. Save the `.env` file.
4. Open the command palette and enter `Azure IoT Edge: Set Default Target Platform for Edge Solution` (For raspberry 3b+ it is ARM32v7.
5. Update the module with your code. In the VS Code explorer, open modules > <module_name> > main.py and insert the code according to your use case. Save the file afterward.
6. If your code contains parameters that might need update in the future, you need to declare the desired properties in the deployment template. In The VS Code explorer, open the `deployment.temaplate.json` file and insert the properties at the bottom of `moduleContent` section. Example:

```
"PythonModule": {
        "properties.desired":{
            "TemperatureThreshold":25
        }
    }
```
With this we can update the module twin in the deployment manifest to set the temperature threshold. You can use the module twin to change the functionality without having to update the module code.

## Deploy modules to device

Use the Visual Studio Code explorer and the Azure IoT Tools extension to deploy the module project to your IoT Edge device. You already have a deployment manifest prepared for your scenario, the deployment.amd64.json file in the config folder. All you need to do now is select a device to receive the deployment.

Make sure that your IoT Edge device is up and running.

1. In the Visual Studio Code explorer, under the Azure IoT Hub section, expand Devices to see your list of IoT devices.

2. Right-click the name of your IoT Edge device, then select Create Deployment for Single Device.

3. Select the deployment.amd64.json file in the config folder and then click Select Edge Deployment Manifest. Do not use the deployment.template.json file.

4. Under your device, expand Modules to see a list of deployed and running modules. Click the refresh button. You should see the new PythonModule running along with the SimulatedTemperatureSensor module and the $edgeAgent and $edgeHub.

It may take a few minutes for the modules to start. The IoT Edge runtime needs to receive its new deployment manifest, pull down the module images from the container runtime, then start each new module.