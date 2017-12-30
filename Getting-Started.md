First, create the project folder.

```bash
mkdir new_project
cd new_project
```

Create the `lib` folder in it and Clone Koturno from github.

```bash
git clone https://github.com/Double-oxygeN/koturno.git lib/Koturno
```

Then, create a new HTML file `index.html`.

```html:index.html
<!DOCTYPE html>
<html>

<head>
  <meta charset="utf-8">
  <title>Koturno Sample Project</title>
</head>

<body>
  <div id="koturno-ui"></div>

  <script src="src/main.js" charset="utf-8" type="module"></script>
</body>

</html>
```

Finally, create the script `src/main.js`.

```javascript:src/main.js
'use strict';
import { Scene, SceneManager, Game } from '../lib/Koturno/koturno-all.js';

window.addEventListener('DOMContentLoaded', () => {
  const scenes = new SceneManager([
    new Scene('title')
  ]);

  new Game({
    scenes,
    firstSceneName: 'title'
  }).center().run();
});
```

That's all! Open `index.html` on your browser.
