### Installation and Set-up

**NOTE: This assumes that you have downloaded Ollama beforehand.  If not,** ***please refer to the appropriate [guide](https://github.com/southern-cross-ai/ModelWorks/wiki/Ollama-Notes).***

In a new terminal run (see below if this doesn't work):
```
docker run -it --name [INSERT CONTAINER NAME] -p 8080:8080 southerncrossai/modelworks:modelworks 
```
(or, alternatively, to run container with GPU:)
```
docker run -it --gpus all --runtime=nvidia --name [INSERT CONTAINER NAME] -p 8080:8080 southerncrossai/modelworks:modelworks /bin/bash
```

Use `cd` to move to the dir you want to work in, then run
```
python3 -m venv ./app/venv

source ./app/venv/bin/activate

pip install open-webui
```

After this is done, write:
```
open-webui serve
```

Then open a new terminal, and reopen your container:
```
docker exec -it "[INSERT CONTAINER NAME]" bash
```

And in your container write the following:
```
source ./app/venv/bin/activate

ollama serve
```

After this, you can open a browser and go to http://localhost:8080

### Navigating Open WebUI

Once you visit http://localhost:8080 you are greeted to a login page:
![image](https://github.com/user-attachments/assets/a34fe309-1ab0-4531-ba1c-b807d7de5421)

If you haven't signed up already, you can do so by entering your email, name, and any password you'd like.  Otherwise, just log in with your pre-existing credentials.

After this, you should be greeted by the following page:
![image](https://github.com/user-attachments/assets/204e9a46-6026-400c-9ac8-ecec884b128f)

If the appropriate instances are being run in the background, you can access them around the top-left corner of the chat window:
![image](https://github.com/user-attachments/assets/05fdd905-0d94-4bb5-92fe-fb3d57c7e656)


