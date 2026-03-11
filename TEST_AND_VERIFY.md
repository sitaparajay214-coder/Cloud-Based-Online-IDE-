# Test & Verify — No Banner, HTML Language Working

Use this to confirm the yellow "Demo Mode" banner is gone and HTML runs correctly.

---

## 1. Yellow demo banner — removed

The demo banner component is **removed** from the app. No "Demo Mode" message is shown on screen.

If you still see the old banner (e.g. from cache):

1. **Stop the dev server** (Ctrl+C).
2. **Delete the Next.js cache:**  
   `Remove-Item -Recurse -Force frontend\.next` (PowerShell) or delete the `frontend\.next` folder.
3. **Restart:** `cd frontend` then `npm run dev`.
4. **Hard refresh the browser:** Ctrl+Shift+R.

---

## 2. Check HTML language is present

- **Homepage:** Open `http://localhost:3000`. In the "Languages" section, **HTML** should be the first card (orange/red color, "HTML" label).
- **Editor:** Open `http://localhost:3000/editor`. Click the language dropdown next to "Run Code". **HTML** should be the first option in the list.

---

## 3. Test HTML run (output in iframe)

1. Go to **http://localhost:3000/editor**.
2. Confirm the editor shows **HTML** (first in the language dropdown) and the default HTML code (e.g. `<!DOCTYPE html>`, "Hello from CodeForge").
3. Click **Run Code** (or press Ctrl+Enter).
4. In the **Output** panel on the right you should see:
   - The HTML page rendered (heading "Hello, Developer!", dark background, a clickable box).
   - **Not** raw HTML text in a `<pre>` block.
5. Optional: change the `<h1>` text in the editor and run again; the output should update.

If you see the rendered page in the output panel, HTML run is working.

---

## 4. Quick checklist

| Check | Expected |
|-------|----------|
| No yellow "Demo Mode" banner at top | Banner does not appear |
| Homepage shows HTML in language grid | HTML is first, 11 languages total |
| Editor language dropdown includes HTML | HTML is first option |
| Run with HTML selected | Output shows rendered page in iframe, not raw code |

If any step fails, clear `frontend\.next`, restart `npm run dev`, and hard refresh the browser.
