# A Guide to Protecting API Keys

API keys are unique identifiers used to authenticate requests associated with your project for usage and billing purposes. They are used to track and control how the API is being used, and link that usage to you or your organization. Often times in data science projects, we need API Keys to programmatically access models and services.

However, API keys can easily end up in the wrong hands and be misused by others if they aren't carefully protected. If someone else has your API key, they can make charges to your account by rapidly calling services with your key. This guide covers best practices in protecting your API keys.

***

The below code examples will assume an OpenAI API key, for reference. If using an API key for another service, variable names will be different, but the overall methods will hold up!

When you generate an API key, you typically only get to see it once. So you should copy the API key from the website and store it somewhere right away. If you lose it, you'll need to generate a new one.

## Storing API Keys Locally
1. **Environment Variables**: Store your API keys in environment variables.
   ```
   %bash
   export OPENAI_API_KEY='your_openai_api_key'
   ```

2. **Configuration Files**: Store keys in a config file. If using this method within a GitHub repository, make sure the file is not included in version control (use .gitignore).
   ```
   #config.yaml
   openai_api_key: your_openai_api_key
   ```

3. **Local Files**: You may also wish to store your API key in a local file so that its easily accessible to copy/paste. In this case, you could, for instance, create a .txt file that stores your API key, which you can simply open to copy the API key from later.
   ```
   (open) api_key.txt
   (paste) your_openai_api_key
   ```
    When using this method, consider protecting the key file. For instance, using `chmod 600 path/to/api_key.txt` will mean that only the 
    owner of the file is allowed to read/write it.

## Using API Keys in Python
1. **Environment Variable**: If your API key is stored as an environment variable, you can easily load it into your code:
   ```
   import os
   openai_api_key = os.getenv('OPENAI_API_KEY')
   ```

2. **Configuration Files**: If your API key is stored in a configuration file:
   ```
   import yaml

   with open('config.yaml', 'r') as config_file:
       config = yaml.safe_load(config_file)
       openai_api_key = config['openai_api_key']
   ```

3. **Using `getpass`**: The `getpass` library provides an easy way to insert your API key into your code, without hard-coding it, by opening a text box to enter the key into. This is great for a notebook setting, particularly in a service like Google Colab, and allows you to directly copy/paste your key in.
   ```
   import os
   from getpass import getpass

   os.environ['OPENAI_API_KEY'] = getpass()
   ```

## Best Practices for API Key Safety
* **Never hardcode API keys in your code.**
* Password-protect any files where you store a key locally for easy copy/paste.
* Use environment variables or configuration files that are **not tracked by version control** (i.e. in your .gitignore).
* Rotate your API keys regularly by deleting old keys and making new ones.
* Monitor your API usage to detect any suspicious activity, and consider adding limits or alerts to ensure you'll be aware of misuse if it happens.

## Handling Multiple Keys and Environment Variables with `python-dotenv`

Often times, you have multiple API Keys for multiple services. And some codes may need to make use of several of these services. This can make defining all API keys in your code somewhat tedious. `python-dotenv` is a package meant to streamline this, as all keys can be added to a single `.env` file, which when loaded into your code, defines all API keys that were contained within the file.

To create and make use of this `.env` file:
1. Create file called `.env` and put it in the root directory of your repository
2. (Ensure that `.env` is added to your .gitignore)
3. Add your API keys to `.env`.
   (i.e., one line of your `.env` file may be: OPENAI_API_KEY='sk-..skdfjsdlfjs')
4. Save the file

   *Note: you may need to `pip install python-dotenv` into your environment*

Then, when you open a python notebook, you just need to add a cell:
   ```
   from dotenv import load_dotenv

   load_dotenv() 
   ```
   to load all of the defined variables into your current environment.