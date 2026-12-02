# How to Customize & Deploy Your Profile README

## 1. Put It Live on GitHub (`raunakjha26/raunakjha26`)
1. On GitHub, create a **public repository** named **`raunakjha26`** (same as your username — GitHub will show a special *"You found a secret!"* banner).
2. Copy everything from this folder (`README.md`, `assets/`, `.github/`) into that repo and push to the `main` branch.

## 2. Enable the Animated Contribution Snake
The snake animation is generated automatically by `.github/workflows/snake.yml`:
1. Open your `raunakjha26/raunakjha26` repo on GitHub.
2. Go to **Settings → Actions → General → Workflow permissions** and select **Read and write permissions**, then click **Save**.
3. Go to the **Actions** tab, click **Generate Contribution Snake**, and click **Run workflow** once (after that it runs daily on its own).

## 3. How to Edit Anything Yourself
- **Bio, bullet points, tech badges, or social links:** Open `README.md` and look for `<!-- EDIT HERE -->` comments. Edit the text or uncomment the LinkedIn / X / Email links.
- **Hero greeting text or colors:** Open `assets/hero.svg`:
  - Colors are at the top under `EDIT COLORS HERE`.
  - Text is at the bottom under `EDIT TEXT HERE`.
- **Footer wave text or colors:** Open `assets/footer.svg` and edit the `<text>` or gradient `<stop>` hex codes.
