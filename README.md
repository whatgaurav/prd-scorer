# PRD Scorer

AI-powered Product Requirements Document (PRD) quality analyzer. Upload your PRD and get an instant score out of 10 with detailed feedback.

## Features

- **10 Evaluation Dimensions**: Problem Statement, Target Users, Success Metrics, Requirements Clarity, Scope Definition, Technical Considerations, Timeline, Risks & Dependencies, Acceptance Criteria, Completeness
- **Free AI Analysis**: Uses free models via OpenRouter (Llama 3.3, Gemma, Mistral)
- **Multiple File Formats**: Upload PDF, DOCX, TXT, or paste text directly
- **Detailed Feedback**: Actionable suggestions for each dimension
- **Beautiful UI**: Modern, responsive design

## Quick Start

1. Get a free API key from [OpenRouter](https://openrouter.ai) (no credit card required)

2. Run locally:
```bash
export OPENROUTER_API_KEY=your-key-here
pip install -r requirements.txt
python prd_scorer.py
```

3. Open http://localhost:8081

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

1. Fork this repo
2. Connect to Render
3. Add `OPENROUTER_API_KEY` environment variable
4. Deploy!

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENROUTER_API_KEY` | Yes | Get free at [openrouter.ai](https://openrouter.ai) |

## License

MIT
