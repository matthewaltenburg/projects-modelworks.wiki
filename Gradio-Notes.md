### Installation and Set-up

In a new terminal run (see below if this doesn't work):
```
docker pull matimedes/southerncrossai:modelworks

docker run -it --name modelworks-container -p 7860:7860 matimedes/southerncrossai:modelworks 
```
or run container with GPU:
```
docker run -it --gpus all --runtime=nvidia --name modelworks-container-gpu -p 7860:7860  matimedes/southerncrossai:modelworks /bin/bash
```

use cd to move to the dir you want to work in then run

```
python3 -m venv ./app/venv

source ./app/venv/bin/activate

pip install gradio

touch ./app/app.py
```

open the app.py file and write the folling inside

```
import gradio as gr

def greet(name, intensity):
    return "Hello, " + name + "!" * int(intensity)

demo = gr.Interface(
    fn=greet,
    inputs=["text", "slider"],
    outputs=["text"],
)

demo.launch(server_name="0.0.0.0", server_port=7860)
```
save that then in the same directory run 
```
python ./app/app.py
```
open a browser and go to http://localhost:7860

### Useful Information

* If you want to make the app.py file from the command line type vi /app.py and then press i to insert code then copy in the necessary code. Then press Esc then type `:wq` then Enter
* Otherwise, you might want to do the following if you want to test files that are already in your system but you are using a non-Linux device:
  * `docker cp "[INSERT LOCAL PATH TO YOUR FILE YOU WANT TO RUN]" [INSERT CONTAINER NAME]:[INSERT DIRECTORY OF CONTAINER YOU WANT TO SAVE THE FILE IN]`
* Alternatively, if you already have Gradio installed in a container but did not expose the port (`-p 7860:7860`), then you can run the following:
  * `docker commit [INSERT CONTAINER NAME] [INSERT WHAT YOU'D LIKE TO CALL YOUR NEW IMAGE]`
  * `docker run -it --name [INSERT WHAT YOU'D LIKE TO CALL YOUR NEW CONTAINER] -p 7860:7860 [INSERT WHAT YOU'D LIKE TO CALL YOUR NEW IMAGE]`
