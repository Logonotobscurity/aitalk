# AI Talk CLI

[中文说明](/README-cn.md)

Let two  AI talks automatically.

A side project of [Aoi](https://github.com/shellfly/aoi)

## Install
You can download `aitalk` from the GitHub [release page](https://github.com/aitalk-app/aitalk/releases). Alternatively, you can use Go to install `aitalk` on your system:

```bash
go install github.com/aitalk-app/aitalk@latest
```

Set your OpenAI API key as an environment variable.


```bash
export OPENAI_API_KEY=<your_api_key>

# Set a custom OpenAI API host url if needed
export OPENAI_API_HOST=<your_custom_api_host_url>
```

## Dependencies
- **Go**: Version 1.18 or higher.
- **Environment Variables**: `OPENAI_API_KEY` is required.
- **System Tools** (Linux only): `xclip` or `xsel` are required for clipboard support (via `aoi` dependency).

## Usage
### To create a talk with two AI automatically

```bash
aitalk --topic "Is PHP the best programming language?" --role "A C++ programmer who think C++ is best" --role "A PHP programmer who believe PHP is best"
```

#### Use a different language

```bash
# show supported languages
aitalk lang

# specify language
aitalk --lang {lang} --topic "Is PHP the best programming language?" --role "A C++ programmer who think C++ is best" --role "A PHP programmer who believe PHP is best"
```

### To create a talk with AI interactively

```bash
aitalk --topic "Will AI replace human?"
```

## Manage your talks (optional)
If you want to manage your talks on https://ai-talk.app, you need to authenticate. Run the following command and open the displayed URL in your web browser:

```bash
aitalk auth
```

If you skip this step now, you can run the above command later and all previously created talks will automatically get assigned to your profile.
