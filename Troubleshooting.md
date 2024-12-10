If you encounter any issues while using LinguaCraft, refer to the `app.log` file for detailed error messages and logs.

## Common Issues

### API Key Errors

**Symptom:** Unable to connect to OpenAI API.
**Solution:** Ensure that your `OPENAI_API_KEY` is correctly set.

### File Not Found
   
**Symptom:** Specified input file does not exist.
**Solution:** Verify the file path and ensure the file exists.

### Dependency Issues

**Symptom:** Missing or outdated dependencies.
**Solution:** Run the following command to update LinguaCraft and its dependencies:
   
```bash
pip install --upgrade LinguaCraft
```

## Checking the Log File

The `app.log` file is located in your root working directory. You can view it using any text editor or by running:

```bash
cat app.log
```
