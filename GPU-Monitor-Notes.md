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
