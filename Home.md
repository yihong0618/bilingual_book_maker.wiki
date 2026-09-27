# bilingual book maker

bilingual book maker translates a book with a language model and writes a bilingual edition: every paragraph of the original, followed by its translation. It reads EPUB, TXT, Markdown, SRT and PDF files. It talks to OpenAI, Anthropic, Gemini, Qwen, any OpenAI-compatible endpoint (a gateway, a reseller, or a model on your own machine), a Codex subscription, and a few machine-translation services.

```bash
pip install -U bbook_maker
export OPENAI_API_KEY=sk-...
bbook_maker --book_name my_book.epub --use_context session
```

That writes `my_book_bilingual.epub` next to `my_book.epub`. The default model is `gpt-5.6-luna`; the default target language is Simplified Chinese (`--language zh-hans`).

## Where to go next

- **Start here:** [Quick start](Quick-start) (one EPUB, one TXT, one PDF) and [Installation](Python) (pip, a checkout, [Docker](Docker)).
- **Have a coding agent?** [Translate with an agent](Translate-with-an-agent): Codex or Claude Code with the repository's skill asks what you have, picks the flags and runs the tool for you.
- **EPUB:** [the command most people need](Translate-an-EPUB), then [recommended settings](Recommended-settings-for-EPUB) for textbooks, small models and local servers; [plan mode](Plan-mode) and [session mode](Session-mode) explain what happens.
- **PDF:** [PDF to bilingual EPUB](PDF-to-bilingual-EPUB) (two pages first, then the whole file), [recommended settings](Recommended-settings-for-PDF) per document type and system, and [installing the PDF extra](Installing-the-PDF-extra).
- **Other formats:** [TXT](TXT), [SRT](SRT) and [Markdown](Markdown), one command each; [which page for which file](Which-page-for-which-file).
- **Endpoints and models:** [Translating with an LLM](Translating-with-an-LLM) (model, key, endpoint, retries, on-device models), the [provider file](Provider-file-and-extra-models), [machine translation](Machine-translation), [prompt files](Prompt-files) and [environment variables](Environment-variables).
- **Reference:** [every command line option](Command-line-options), and [the measurements behind the defaults](All-evaluations).

## Use it on material you may translate

Use it only with material you have the right to translate — works for which you hold the necessary rights, suitably licensed or permitted works, public-domain books, or uses otherwise allowed by applicable law. Before using this tool, please review the project's **[disclaimer](Disclaimer)**.
