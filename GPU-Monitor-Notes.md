## Setting Up GPU Monitoring
### Start a GPU-enabled container: `modelworks-container-gpu`
```
docker start -ai modelworks-container-gpu
```
* Run the model that needs monitoring, such as **OLLAMA**:
```
ollama serve
```

***

### Open a new terminal and execute a command inside the running container:
```
docker exec -it modelworks-container-gpu bash
```
Run the monitoring command:
```
nvidia-smi
```
or 
### Get **real-time** (per-second) GPU monitoring:
```
watch -n 1 nvidia-smi
```
> ⚠️Note: Do not use the nvtop command, as starting it in a new terminal may cause monitoring conflicts.

<img width="509" alt="1742949790491" src="https://github.com/user-attachments/assets/1309be04-8d93-4e9c-baf2-af03a2bbf921" />

