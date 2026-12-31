<picture><source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg"><img src="assets/header-light.svg" width="100%" alt="Alexandr Yermakov. Machine learning for food safety, medical imaging and satellite data."></picture>

I'm a student at the University of Manitoba and an intern at the Canadian Food Inspection Agency's AI Lab. I build machine learning systems from the raw data up, and I spend a lot of that time checking whether the model is actually right.

The chart above is the idea behind SmartShelf: learn what a fresh product smells like, lock that in, and notice when it drifts.

### Projects

<p>
<a href="https://github.com/ai-cfia/food-recall-monitor"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/food-recall-monitor-dark.svg"><img src="assets/food-recall-monitor-light.svg" width="400" alt="Food Recall Monitor: Turns recall notices from France, Germany and the UK into structured English alerts."></picture></a>
<a href="https://github.com/MassonMassoniy/SmartShelf"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/smartshelf-dark.svg"><img src="assets/smartshelf-light.svg" width="400" alt="SmartShelf: Low-cost sensor nodes that learn each product’s baseline and flag it when it starts to turn."></picture></a>
<a href="https://github.com/alex-and-ye/RSNA-USRA25"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/rsna-dark.svg"><img src="assets/rsna-light.svg" width="400" alt="Breast cancer detection: 54,706 mammograms, about 2% with cancer. Mostly a lesson in measuring models honestly."></picture></a>
<a href="https://github.com/alex-and-ye/convnext-eurosat"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/eurosat-dark.svg"><img src="assets/eurosat-light.svg" width="400" alt="ConvNeXt on EuroSAT: A 3-channel photo model taught to read 13 satellite bands. 99.09% test accuracy."></picture></a>
</p>

<details>
<summary><b>How does Food Recall Monitor keep an LLM from making things up?</b></summary>
<br>

A local Qwen2.5 14B model translates, summarizes and structures each recall, and every step is checked before the next one runs. The product name, date and source link are taken from the original page whenever possible, not from the model. I added that after a benchmark where one model invented recall URLs.

I built the data and LLM side, and my teammate Varun built most of the dashboard and map.
</details>

<details>
<summary><b>Why not use the gas sensor's built-in index in SmartShelf?</b></summary>
<br>

The built-in index keeps adapting, so slow spoilage can start to look normal. SmartShelf learns a baseline for each product after a 60-minute settling period, then freezes it. Readings are scored by how far they move from that baseline.

Built with Vassiliy at the University of Manitoba, supervised by Dr. Chyngyz Erkinbaev.
</details>

<details>
<summary><b>What goes wrong when only 2% of scans show cancer?</b></summary>
<br>

A model that always answers "no cancer" is 98% accurate and useless. Ours looked good on balanced data (F1 near 0.48), then dropped sharply at the real 2% rate. The repo's report covers what we tried, what failed and what I would do first next time.

Built with Duc Do, supervised by Dr. Carson Leung.
</details>

<details>
<summary><b>How do you give a photo model 13 colour channels?</b></summary>
<br>

Put the pretrained red, green and blue filters where those bands sit in the satellite data, and start the other ten from their average. Fine-tuning from there reached 99.09%, against 97.68% from scratch and 94.49% with the backbone frozen.

A team of three for COMP 4360.
</details>

### What I work with

**Models** PyTorch, LangGraph, Ollama, ChromaDB<br>
**Backend** Python, FastAPI, Flask, SQLite, Docker<br>
**Front end and hardware** Next.js, TypeScript, ESP32, Raspberry Pi, Bluetooth LE

### My year in 3D

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/alex-and-ye/alex-and-ye/output/landscape-dark.svg"><img src="https://raw.githubusercontent.com/alex-and-ye/alex-and-ye/output/landscape.svg" width="100%" alt="My GitHub contributions over the past year as a 3D landscape, with charts of languages and activity"></picture>

### The same year, eaten by a snake

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/alex-and-ye/alex-and-ye/output/snake-dark.svg"><img src="https://raw.githubusercontent.com/alex-and-ye/alex-and-ye/output/snake.svg" width="100%" alt="A snake eating its way through my GitHub contribution graph"></picture>
