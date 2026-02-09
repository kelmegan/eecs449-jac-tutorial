# Jac Tutorial Extra Credit

## Student Info
Megan Kelly (UMID: 88405273)

## Feature Description

<!-- TODO: add A brief description of the feature you added and A short explanation of how your feature works and where the relevant code is located-->

I add theme toggling for light and dark mode on my todo app. The styles.css file contains the css variables that define light and dark mode. The definition of the toggling function as well as the addition of a toggle button is in frontend.cl.jac while the implementation of the toggling function is in frontend.impl.jac. I also added a color slider to tint the color of the page in each theme which follows a similar organization.

## Running the Application

0. Open python environment `source jaseci-env/bin/activate` or other path if different
    * Can create environment with `python -m venv jac-env`

1. Install jac:`pip install jaseci`

2. Verify installation with `jac --version`

3. Set environment variable for LLM API key via terminal 

    `export ANTHROPIC_API_KEY="sk-ant-..."`

    * Can use other keys such as OpenAI or Google but must update the model in main.jac accordingly

4. Change to the application folder 

    `cd my-todo-app`
5. Run `jac start main.jac`