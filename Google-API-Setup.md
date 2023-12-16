# Google API Setup

LetMeDoIt integrates use of Google APIs to run the following service:

* Gemini Pro
* Google Cloud Text-to-speech

# Set up your Google Cloud Platform project

1. Go to https://console.cloud.google.com/

2. Select a project > NEW PROJECT

Project name: letmedoitai

3. Set up billing information

MENU > Billing > Payment method

4. Set up service account

MENU > MORE PRODUCTS > IAM & ADMIN > Service Accounts

Create service account

Service account name: letmedoitai

Service account ID: letmedoitai

Service account description: letmedoitai

CREATE AND CONTINUE

Select a role > Owner > CONTINUE > DONE

5. Download JSON file

Actions (3-dot-button) > Manage keys > ADD KEY > Create new key > JSON

# Enable APIs

## Gemini Pro

https://console.cloud.google.com/vertex-ai

## Text-to-speech

https://console.cloud.google.com/speech/text-to-speech

# Information about Pricing

## Gemini Pro

Reference: https://ai.google.dev/pricing

Input will cost $0.00025 per character, while output will be priced at $0.00005 per character. At the time of writing, Google is offering a limited-time opportunity for developers to try Gemini Pro for free on Vertex AI until early next year, i.e. 2024.

![Screenshot from 2023-12-16 09-31-19](https://github.com/eliranwong/letmedoit/assets/25262722/36d1d113-6f88-412c-93f8-248c32be255f)

## Text-to-speech

Reference: https://console.cloud.google.com/speech/text-to-speech

Text-to-Speech is priced based on the number of characters sent to the service to be synthesized into audio each month. The first 1 million characters for WaveNet voices are free each month. For Standard (non-WaveNet) voices, the first 4 million characters are free each month. After the free tier has been reached, Text-to-Speech is priced per 1 million characters of text processed.
