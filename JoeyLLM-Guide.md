### Installation and Setup

* Go to the Modelworks GitHub repository (linked [here](https://github.com/[southern-cross-ai/ModelWorks](https://github.com/southern-cross-ai/ModelWorks)))
* Under `/api/`, download `main.py` (linked [here](https://github.com/[southern-cross-ai/ModelWorks](https://github.com/southern-cross-ai/ModelWorks/blob/main/api/main.py))) onto your local device
* *(from here, instructions may vary)*
  * **PERSONAL VERSION**
    * Open WSL
    * Create a python environment (if you haven't already): `python -m venv venv`
    * Open your python environment (using the `source venv` command)
      * (keep in mind that you might need to run `pip install openai` in your environment)
    * Run `main.py`
    * You should now be able to talk to JoeyLLM!
  * **DEPLOYABLE VERSION**
    * Find a suitable repository (e.g. `/app/api/chat/`)
    * Create (or adjust) a `route.ts` file based on the `main.py` file you downloaded
    * Link the file to your program somehow (depending on how you will implement it)
      * In the context of NextJS (more information found [here](https://github.com/southern-cross-ai/ModelWorks/wiki/Javascript-Notes-(Frontend))), the `route.ts` file was linked in the following way under `app/page.tsx`:

         <img width="409" height="57" alt="image" src="https://github.com/user-attachments/assets/f1164978-9282-4d19-82cd-ebf7d06cc0ba" />


### Tips and Tricks

* Again, issues may arise depending on what device you are working on.  In that case, please communicate with Modelworks team members, or seek out sources on the internet.
* Furthermore, AI usage (such as [Claude.ai](https://claude.ai/)) is allowed for any necessary troubleshooting.
