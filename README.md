<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/images/banner-dark.webp">
  <img alt="StreamRAG website: The product site and live demo for StreamRAG, built with Next.js." src=".github/images/banner-light.webp" width="100%">
</picture>

# StreamRAG website

The product site for [StreamRAG](https://github.com/Krrish2004/StreamRAG), a live code graph for AI coding tools. It explains how the pipeline works, shows the benchmarks and includes a simulated code graph you can watch update.

**[Open the site](https://streamrag-frontend.vercel.app/)**

## Run it

```bash
git clone https://github.com/Krrish2004/STREAMRAG-Frontend.git
cd STREAMRAG-Frontend
npm install
npm run dev
```

Then open http://localhost:3000. `npm run build` makes the production build and `npm run lint` checks the code.

## What it is built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Motion.

The page is put together in `src/app/page.tsx`, and each section is one file in `src/components/`: `Hero`, `Problem`, `Architecture`, `Benchmarks`, `LiveGraphSimulation`, `TerminalDemo`, `Install` and others.

## License

See [LICENSE](LICENSE).
