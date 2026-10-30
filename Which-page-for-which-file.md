# Which page for which file

The file's extension picks how it is read. Find yours:

| if your file is… | start with | then read |
|---|---|---|
| an EPUB | `bbook_maker --book_name book.epub --use_context session` | [EPUB](Translate-an-EPUB), [Recommended settings for EPUB](Recommended-settings-for-EPUB) |
| a PDF | `python make_book.py --book_name book.pdf --to-epub --pages 1-2 --test` | [PDF to bilingual EPUB](PDF-to-bilingual-EPUB), [Recommended settings for PDF](Recommended-settings-for-PDF) |
| a plain-text file | `bbook_maker --book_name book.txt --batch_size 20` | [TXT](TXT) |
| subtitles | `bbook_maker --book_name talk.srt --accumulated_num 400` | [SRT](SRT) |
| a Markdown document | `bbook_maker --book_name doc.md --prompt prompt_template.json --use_context session` | [Markdown](Markdown) |

A PromptDown `.md` file is a prompt, not a book: it goes to `--prompt`, and a Markdown book goes to `--book_name`.

## An EPUB without a plan

If you want only chosen tags translated, turn the plan off and name the tags:

```bash
bbook_maker --book_name test_books/animal_farm.epub --plan-classify none --translate-tags div,p
```

If a book keeps text outside any tag, `--allow_navigable_strings` adds it too. A plan already covers both, so these are for books where you want exact control. A well-formed EPUB gives better results either way.
