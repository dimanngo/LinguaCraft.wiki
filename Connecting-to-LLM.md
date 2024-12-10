## Obtain Your OpenAI API Key

To work with OpenAI’s models, you need a [paid OpenAI API key](https://help.openai.com/en/articles/4936850-where-do-i-find-my-secret-api-key). Note that this is different from a "ChatGPT Plus" subscription.

## Setting Up OPENAI_API_KEY

### macOS / Linux

**Temporary setup** (surrent terminal session):
1. Open a terminal.
2. Run the following command:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

3. The key will be available for this terminal session only.

**Permanent Setup** (across terminal sessions):
1. Open the configuration file for your shell:
    - For zsh (default shell on macOS):

    ```bash
    nano ~/.zshrc
    ```

    - For bash (older macOS versions or if manually switched):

    ```bash
    nano ~/.bash_profile
    ```

2. Add the following line:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

3. Save and close the file (Ctrl+O, Enter, Ctrl+X).
4. Reload the configuration to apply changes:
    • For zsh:
    ```bash
    source ~/.zshrc
    ```
	• For bash:
    ```bash
    source ~/.bash_profile
    ```

### 2. Windows

**Temporary Setup** (Current Command Prompt Session):

1. Open a Command Prompt.
2. Run the following command:

```bash
set OPENAI_API_KEY=your-api-key-here
```

3. The key will be available for this session only.

**Permanent Setup** (system-wide or user-specific):

1. Open the Start Menu, search for Environment Variables, and select "Edit the system environment variables."
2. In the System Properties window, click Environment Variables.
3. Under User variables (for the current user) or System variables (for all users), click New.
4. Fill in the details:
    - Variable Name: OPENAI_API_KEY
    - Variable Value: your-api-key-here
5. Click OK to save changes.
6. Restart your Command Prompt or IDE to apply the new configuration.

### Verify the Environment Variable

On macOS/Linux:

```bash
echo $OPENAI_API_KEY
```

On Windows:

```bash
echo %OPENAI_API_KEY%
```
