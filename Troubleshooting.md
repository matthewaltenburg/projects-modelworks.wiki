(always feel free to update this with the errors you come across, whether you're the only one or the whole team is going through it)

### Python-specific

* ***"I can't run any `pip` or `python` instructions!"***
  * Are you in your Python environment?  If not, run the following:
    * `python3 -m venv ./app/venv` (if you have not set it up yet)
    * `source ./app/venv/bin/activate`
* ***"The terminal does not recognise a module I installed!"***
  * Ensure you are in the Python virtual environment (see above)
  * Run (or re-run) `pip install [insert module name here]` in your terminal
    * (be careful and make sure you run the right name!)
  * Retry running your Python file

### Gradio-specific

* ***"I tried visiting the port and nothing is there!"***
  * Are you in [localhost](http://localhost:7860/) or 0.0.0.0?  
    * If it is the latter, use the former link instead.
* ***"The terminal cannot find a module named "gr", but I installed Gradio already!"***
  * Does the error trace back to `external.py` (e.g. "/app/venv/lib/python3.12/site-packages/gradio/external.py")?
    * If so, go to that file.
    * Change the line `(insert)` to `(insert)`.
    * (**NOTE:** This has so far only happened when using ChatInterface, so this could just be an error isolated to that)

### Ollama-specific

* ***"My Ollama model is returning a NewConnectionError!"***
  * Do you have a running instance of Ollama?  If not, do the following:
    * Run `ollama serve`
    * Open another terminal
    * Execute your Docker container again
      * You can do this by running `docker exec [container name] bash`
    * Run the Ollama file you tried to run earlier
