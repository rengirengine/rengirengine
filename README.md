# Burak Can Arıkan

I graduated from the University of Trento in 2026 with a bachelor's degree in Computer, Communications and Electronic Engineering. My thesis and five course projects are listed first in the table below, followed by seven personal projects. I wrote the last four for my website, [canarikan.com](https://canarikan.com/).

| Project | Description | Language |
|---|---|---|
| [genn-sr-experiment](https://github.com/rengirengine/genn-sr-experiment) | Bachelor's thesis on the effect of receptor-neuron noise on odor discrimination in a spiking model of the honeybee antennal lobe. I specified the confirmatory test before running the 640 experimental conditions on a GPU. | Python |
| [ald-systolic-matmul](https://github.com/rengirengine/ald-systolic-matmul) | Tiled systolic-array matrix multiplier for an iCE40 FPGA. I verified the design with self-checking testbenches and measured its timing after place and route. | VHDL, C |
| [maze-generator](https://github.com/rengirengine/maze-generator) | Generator of perfect mazes, parallelized with OpenMP and MPI. I measured a speedup of 50 with 64 ranks on the university's HPC cluster. | C |
| [my-little-environment](https://github.com/rengirengine/my-little-environment) | Indoor climate monitor based on an Arduino UNO R4 WiFi. Its readings are displayed on a web dashboard and logged to Google Sheets, with alerts sent through Telegram. | C++ |
| [sentinel2-landcover](https://github.com/rengirengine/sentinel2-landcover) | Land-cover classifier for Sentinel-2 imagery, trained on ESA WorldCover labels and evaluated with spatial cross-validation. | Python |
| [vision-and-recognition](https://github.com/rengirengine/vision-and-recognition) | MLP and CNN classifiers for images of cats and dogs, together with an SVM trained on salary data. | Jupyter |
| retrospectrum | Rewrite of SmokePing, the network latency monitor, with the scheduler in Elixir/OTP and the measurement code in Go. The storage layer is my port of rrdtool's logic to Go, with support for exporting the metrics. I also implemented the handling of laptop sleep and the automatic discovery of the gateway. The program is packaged for Docker and has an extensive test suite that runs in CI. | Go, Elixir |
| calculator | Calculator web app with a React frontend. I wrote the REST API in Go with IEEE 754 decimal128 arithmetic and verified 24,000 of its results against an independent implementation in Elixir. I implemented the input logic as a state machine of pure functions. Test coverage is 96% for the backend and 100% for the frontend. The app is packaged as a 16.5 MB container that runs as a non-root user. I also wrote Kubernetes manifests for its deployment, together with a logging configuration for Loki and Grafana. | Go, Elixir, TypeScript |
| baikal | Procedural soundtrack for an animation, synthesized from noise with models of Doppler shift and air absorption. I ported the gust-field function of the animation's C renderer to NumPy, matching its output to within 2.4e-8. Eight of the eleven stems are bit-identical to the original renders. | Python |
| [blog](https://github.com/rengirengine/blog) | Source code of my website, written in static HTML and CSS without JavaScript. | CSS |
| [blog-builder](https://github.com/rengirengine/blog-builder) | Static site generator for my website. I wrote its Markdown parser, with support for wiki links, and added an Atom feed. | Elixir |
| [marble-halt](https://github.com/rengirengine/marble-halt) | Computation of the CSS keyframes for the background animations of my website, which decelerate to a standstill. | Elixir |
| [windowlight](https://github.com/rengirengine/windowlight) | Generation of the pixel-art switch for the day and night themes of my website. | Elixir |
