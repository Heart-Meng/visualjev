# VisualJevBench Project Page

VisualJevBench is a benchmark for evaluating adversarial robustness and visual reasoning in vision-language models.

- Paper: https://arxiv.org/abs/2611.25435v1
- Dataset: https://huggingface.co/datasets/yeqizeng/Bench_v1
- Code: https://github.com/Heart-Meng/visualjev

This repository contains a lightweight static website. It requires no npm dependencies, build tools, backend, or API key. All paths are relative and work with the GitHub Pages project path `/visualjev/`.

## Deployment

1. Push `index.html`, `style.css`, `site.js`, `assets/`, and `.nojekyll` to the root of the `main` branch.
2. Open **GitHub Repository → Settings → Pages**.
3. Select **Deploy from a branch**, choose `main`, and select `/ (root)`.
4. After deployment, visit <https://heart-meng.github.io/visualjev/>.

The first deployment may take a few minutes.

## Authors

Li Zeng · Yeqi Zeng · Hengkai Liang · Shiguo Wang · Meng Xie · Zeyu Ye · Jinheng Zhang · Xianlong Wang · Ziqi Zhou · Hangtao Zhang

## Contact

For questions, collaboration, or release-related inquiries, please contact Meng Xie at xiemengl595@163.com.

## Repository files

- `index.html`: page content, resource links, authors, and benchmark values
- `style.css`: responsive layout and visual styling
- `site.js`: question-type tab interaction
- `assets/overview.png`: benchmark overview figure

The repository contains the public project page and its supporting visual assets.
