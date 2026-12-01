# Personal task homepage

A small, static JavaScript single-page application for GitHub Pages. Add question tasks, answer them on the page, and export or import the full task list as JSON. The app also keeps a copy in the current browser using local storage.

## Task JSON format

```json
{
  "version": 1,
  "tasks": [
    {
      "id": "example-1",
      "type": "question",
      "question": "What would you like to do?",
      "answer": "",
      "completed": false
    }
  ]
}
```

Download the starter file [`tasks.json`](tasks.json), or use **Save JSON** on the page to export the current state. **Load JSON** imports a file and replaces the current task list.

GitHub Pages is enabled for this repository; publish the `main` branch from the repository's Pages settings if the site is not already deployed. The homepage will then be available at `https://y-wfm.github.io/`.
