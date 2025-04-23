### Installation and Set-up

**NOTE: This assumes that you have downloaded Ollama beforehand.  If not,** ***please refer to the appropriate [guide](https://github.com/southern-cross-ai/ModelWorks/wiki/Ollama-Notes).***

In a new terminal run (see below if this doesn't work):
```
docker run -it --name [INSERT CONTAINER NAME] -p 8080:8080 southerncrossai/modelworks:modelworks 
```
or, alternatively, to run container with GPU:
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

***

### Navigating Open WebUI

If this is your first time, you would need to create an admin account to access the rest of Open WebUI.  
![image](https://github.com/user-attachments/assets/87dfd903-4e36-4ed8-845c-313f3b9ee02a)

You can do so by entering your email, name, and any password you'd like.  
![image](https://github.com/user-attachments/assets/cf133254-1a11-4bcf-bdc1-54bd5f8bfc44)

Otherwise, just log in with your pre-existing credentials.
![image](https://github.com/user-attachments/assets/a34fe309-1ab0-4531-ba1c-b807d7de5421)

After this, you should be greeted by the following page:
![image](https://github.com/user-attachments/assets/947fd5a0-3db3-40e9-a707-6d66437931af)

If the appropriate instances are being run in the background, you can access your models around the top-left corner of the chat window:
![image](https://github.com/user-attachments/assets/29c352cb-8389-4016-b7c5-613b2e0e65de)
![image](https://github.com/user-attachments/assets/05fdd905-0d94-4bb5-92fe-fb3d57c7e656)
* Again, this guide assumes you have downloaded Ollama in your container.  If you haven't done so already, [install the models you'd like to use](https://github.com/southern-cross-ai/ModelWorks/wiki/Ollama-Notes).

Another important tab to visit is the Workspaces one located near the top-left corner of your whole screen:
![image](https://github.com/user-attachments/assets/d2a98920-3e9e-4c48-9990-ad7eea504a37)

From there you can locate your models, knowledge, prompts, and tools, which can help with customising and improving your UI:
![image](https://github.com/user-attachments/assets/c7e2b7db-92fc-48dd-ba6c-5a793cc62451)


### Features

#### Response Ratings

When a model sends a response, Open WebUI gives the user the option to rate it:
![test](https://s4.ezgif.com/tmp/ezgif-4425875edf3dad.gif)

This can be used for features involving assessing the confidence or satisfaction score related to the model's responses.

***


