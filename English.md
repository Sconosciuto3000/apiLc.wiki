# Introduction

**apiLowCost** is an AI-powered image, music and video (with audio) generation service at a low price.

**Pricing**:
- < 1,000 photos: $0.01 per photo
- 1,000 4K photos: $5
- 2,500 4K photos: $10
- 5,000 4K photos: $15
- 1-minute video: $1

**Processing Time**:

  The API takes about 3 seconds to generate a single image, while it takes 1–2 minutes to generate a 5-second video.

# Instructions

## Image Generation
Use long, complex sentences as prompts. To generate multiple images, each prompt must end with a line break.

## Video Generation
To generate an AI video, the prompt must meet the following requirements:
1. Do not use periods, exclamation points, or question marks in the prompt.
2. To end a sentence, press Enter. Each sentence counts as 5 seconds of the final result.
3. For each sentence, repeat the subject(s) to ensure the model does not make errors when generating faces or characters.
4. Sentences must contain as many details as possible: the more details, the more accurate the videos will be.

## Music Generation
1. To separate the style from the body of the song, use 3 hashtags (`###`).
> Example:
>
> `### Rock, Upbeat`
>
> `### [Intro]`
>
> ...

# API for Developers

## Introduction

apiLc can also be used by developers (web, software, etc.) through our public API.

## Creating an Account

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/create_account`
macOS or Linux: `curl -X POST https://api.apilc.ch/v1/create_account`

The command will return output similar to `{"status": "ok", "details": {"account_id": "...", 'account_token": "..."}}`

**IMPORTANT!** Save the ID and token to avoid losing access to your account

## Top Up Funds

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/top-up -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "amount": "(amount_to_top_up)"}'`

macOS or Linux: `curl -X POST https://api.apilc.ch/v1/top-up -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "amount": "(amount_to_top_up)"}'`

The command may return different outputs:
* `{"status": "ok", 'url": "(payment_url)"}`
* `{"status": "error", "details": {"error": "..."}`

## Content Generation

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/generate -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "type": "(img, video, or music)", "prompt": "(your_prompt)", "quantity": "(1 for a single image, 2 for multiple images (see instructions))", "over_10s": "(true or false, for videos only)"}'`

macOS or Linux: `curl -X POST https://api.apilc.ch/v1/generate -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "type": "(img, video, or music)", "prompt": "(your_prompt)", "quantity": "(1 for a single image, 2 for multiple images (see instructions))", "over_10s": "(true or false, for videos only)"}'`

The command can return several different outputs:
* `{"status": "ok", "details": {"order": "(order_nr)"}}`
* `{"status": "error", "details": {"error": "Insufficient funds"}}`
* `{"status": "error", "details": "'error": "Invalid Password"}}`
* `{"status": "error", "details": {"error": "Account does not exist"}}`

## Download

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/download -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "order": "(all or order number, in string format)"}'`

macOS or Linux: `curl -X POST https://api.apilc.ch/v1/download -H "Content-Type: application/json" -d '{"account_id": "(your_account_id)", "account_token": "(your_account_token)", "order": "(all or order number, in string format)"}'`

The command may return different outputs:
* `{"status": "ok", "details": {"redirect": "(download_link)"}}`
* `{"status": "wait", "details": {"error": "wait"}}`
* `{"status": "error", "details": {"error": "Invalid Token"}}`
* `{"status": "error", "details": {"error": "Invalid order"}}`
* `{"status": "ok", "details": {"orders_ok": "(ready orders)", "wait_orders": "(unready orders)"}}`
* `{"status": "error", "details": {"error": "Invalid Password"}}`
* `{"status": "error", "details": {"error": "Account does not exist"}}`

**IMPORTANT!** To download the file, you MUST send a POST request to the download endpoint to unlock the files.

# Models Used

## Image Generation
Krea-2-Turbo + 4K upscaler RealESRGAN_x4plus

## Video Generation
LTX-2.5