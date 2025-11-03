# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CV Strength Coach is a Streamlit web application that provides AI-powered career coaching based on Clifton Strengths. The app conducts conversational interviews using OpenAI's GPT-4, then generates personalized summaries and action plans that can be emailed to users.

## Running the Application

```bash
# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

## Required Configuration

The application requires Streamlit secrets in `.streamlit/secrets.toml` (not tracked in git):

```toml
SECRET_KEY = "your-openai-api-key"
GMAIL_SENDER = "your-gmail-address"
GMAIL_PASS = "your-gmail-app-password"
```

## Architecture

### State Machine Flow

The app uses a state machine pattern with three main states managed through `st.session_state`:

1. **Intro**: User selects their Clifton Strengths (up to 10) and chooses a coaching topic
2. **Questions**: GPT-4 conducts an interview with 2 questions (configurable via `MAX_QUESTIONS`)
3. **Summary**: GPT-4 generates a summary and action items, which can be emailed to the user

### Data-Driven Configuration

All prompts, UI text, and coaching topics are stored in `data.xlsx` with the following sheets:
- `pages`: Page titles, subheaders, and markdown content for each state
- `topic_prompts`: Coaching topics with guidance and summary prompts
- `prompts`: System messages and other AI prompts
- `text`: UI labels, placeholders, and error messages
- `clifton_strengths`: List of available Clifton Strengths

The Excel file is loaded once and cached in session state via `load_data()`.

### Session State Management

Session state (aliased as `ss` throughout the code) stores:
- `messages`: OpenAI chat history array
- `state`: Current state in the state machine
- `model_reply`: Last GPT-4 response
- `user_reply`: User's current input
- `current_topic`: Selected coaching topic
- `counts`: Question counter
- `user_info`: User selections (strengths, etc.)

### OpenAI Integration

The app uses the legacy OpenAI Python client (v0.27.4) with streaming:
- Model: GPT-4
- Streaming enabled for real-time response display
- Built-in retry logic (up to 10 attempts with 2-second delays)
- Uses deprecated `openai.ChatCompletion.create()` and `st.experimental_rerun()`

### Email Functionality

`emailing.py` provides:
- `send_email()`: Sends HTML emails via Gmail SMTP
- `add_html_blocks()`: Template replacement for `email_template.html`
- `github_markup_to_html()`: Converts markdown to HTML using the `markdown` library

Action items from GPT-4 are split on `::Suggestion::` delimiter and converted to markdown bullets before emailing.

## Key Dependencies

- `streamlit==1.21.0`: Web framework
- `openai==0.27.4`: Legacy OpenAI API client
- `pandas==1.5.3`: Excel data loading (pinned due to Streamlit compatibility)
- `openpyxl==3.1.2`: Excel file engine
- `markdown==3.4.3`: Markdown to HTML conversion

## Common Gotchas

- The app uses deprecated Streamlit APIs (`st.experimental_rerun()`)
- OpenAI client is the legacy v0.27.x version, not the modern v1.x client
- Pandas is pinned to 1.5.3 because Streamlit 1.21.0 doesn't support 2.x
- State changes require `st.experimental_rerun()` to update the UI
- The `match` statement for state handling requires Python 3.10+
