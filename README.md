# Personal task homepage

A small, static JavaScript single-page application for GitHub Pages with a dark theme. Add text-question and picture tasks, complete them on the page, and export or import the full task list as JSON. The app also keeps a copy in the current browser using local storage.

## Task JSON format

```json
{
  "version": 1,
  "title": "My Tasks",
  "tasks": [
    {
      "id": "example-1",
      "type": "question",
      "question": "What would you like to do?",
      "answer": "",
      "completed": false
    },
    {
      "id": "example-2",
      "type": "picture",
      "question": "Upload a picture for this task",
      "answer": "",
      "completed": false
    }
  ]
}
```

Set the top-level `title` property in the JSON file to configure the page heading and browser tab title. If omitted, the title defaults to `My Tasks`.

Picture answers are stored in `answer` as image data URLs (for example, `data:image/png;base64,...`). JSON import/export, local browser storage, and uploaded images are supported entirely client-side. Uploaded pictures are limited to 5 MB.

Download the starter file [`tasks.json`](tasks.json), or use **Save JSON** on the page to export the current state. **Load JSON** imports a file and replaces the current task list and title.

GitHub Pages is enabled for this repository; publish the `main` branch from the repository's Pages settings if the site is not already deployed. The homepage will then be available at `https://y-wfm.github.io/`.
