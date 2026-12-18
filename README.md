# Healthcare Chatbot

**More Clarity at :** https://siddhubn.github.io/Healthcare-Chatbot/

A Django demo of a hospital-themed chat interface. It looks up lowercased messages by exact match in a local JSON response list, selects a reply, and falls back to a default when there is no match. It does not call an AI model or external API.

## Run locally

Use Python 3.10–3.13. From the repository root, in a virtual environment:

```sh
python -m pip install 'Django>=5.1,<5.2'
python manage.py migrate
python manage.py runserver
```

Open [the chat UI](http://127.0.0.1:8000/chatbot/). Django renders the UI from a template and uses SQLite for development. Edit `chatbot/responses.json` to change the supported prompts and reply lists.

This is a rule-based demo, not a clinical tool. Do not enter patient information or use its replies as medical guidance.
