## Azure IoT Hub and device identity creation

1. create iot hub
```
az group create --name IoTEdgeResources --location eastus2
az iot hub create --resource-group IoTEdgeResources --name {hub_name} --sku F1 --partition-count 2
```

2. register device identity
```
az iot hub device-identity create --hub-name {hub_name} --device-id myEdgeDevice --edge-enabled
```

3. If you want a quick deployment on an example virtual machine, then follow
```
az deployment group create \ 
--resource-group IoTEdgeResources \ 
--template-uri "https://aka.ms/iotedge-vm-deploy" \ 
--parameters dnsLabelPrefix='<REPLACE_WITH_VM_NAME>' \ 
--parameters adminUsername='azureuser' \ 
--parameters deviceConnectionString=$(az iot hub device-identity connection-string show --device-id myEdgeDevice --hub-name 
<REPLACE_WITH_HUB_NAME> -o tsv) \ 
--parameters authenticationType='password' \ 
--parameters adminPasswordOrKey="<REPLACE_WITH_PASSWORD>"
```

Or else follow these step to add an edge device...

## Azure IoT Edge Device

1. From IoT Hub go to IoT Edge and select create device, or use the CLI:
```
az iot hub device-identity create --device-id device_id_here --hub-name hub_name_here --edge-enabled
```

2. See the device on IoT Edge
```
az iot hub device-identity list --hub-name hub_name_here
```

3. Now, we have to link the physical device with its identiy on IoT Hub. Copy its connection string
```
az iot hub device-identity connection-string show --device-id [device_id] --hub-name [hub_name]
```

4. Download the repository configuration package that mathces the OS of the device.
  
  4.1 For Raspberry OS
```
curl https://packages.microsoft.com/config/debian/stretch/multiarch/prod.list > ./microsoft-prod.list
```

  4.2 For Ubuntu Server
```
curl https://packages.microsoft.com/config/ubuntu/18.04/multiarch/prod.list > ./microsoft-prod.list
```

Then, do:
```
sudo cp ./microsoft-prod.list /etc/apt/sources.list.d/ && \
curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg && \
sudo cp ./microsoft.gpg /etc/apt/trusted.gpg.d/ && \
sudo apt-get update && \
```

5. Now, we have to install a container engine on our edge device.
```
sudo apt-get update
curl -sSL get.docker.com | sh && sudo usermod pi -aG docker && sudo reboot
```

6. Install the IoT Edge runtime
```
sudo apt-get -y install iotedge

```

7. Provision the device with its cloud identity
```
sudo iotedge config mp --connection-string 'PASTE_DEVICE_CONNECTION_STRING_HERE'
sudo iotedge config apply

```

  7.1 To see the configuration file generated,
```
sudo nano /etc/aziot/config.toml
```

  7.2 Check the IoT Edge service status
```
sudo iotedge system status
```

  7.3 View all the modules running on your IoT Edge device
```
sudo iotedge list
```