 In the early hours of today, Alibaba’s Tongyi Lab released Wan 2.2 in full—weights, code, and a ready-to-run Gradio demo—under [github.com/Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2). Stars on the repo raced past five digits before sunrise, proof the community has been waiting for this.

I pulled the [[text](url)](https://www.artany.ai/models/wan-ai) 14 B model locally and fired it up on a single RTX 3070 8 GB card. In FP16, it delivered a 5-second 720 p cinematic clip in 4 min 12 s—clean frames, natural lighting, fluid motion. If your hardware is lighter, the [[text](url)](https://www.artany.ai/models/wan-ai) 1.3 B flavor needs just 8.19 GB VRAM and outputs 480 p in 1 min 55 s, still well above expectations.


Feature-wise, [[text](url)](https://www.artany.ai/models/wan-ai) bundles text-to-video, image-to-video, first-to-last-frame interpolation, bilingual kinetic subtitles, and even video-to-audio into one command. Type a prompt, upload a poster, or supply two keyframes—everything else is automatic. Subtitles arrive animated and support mixed Chinese-English text, making “one-click filmmaking” real.

Under the hood, [[text](url)](https://www.artany.ai/models/wan-ai) pairs the latest Wan-VAE with a DiT backbone, enabling 1080 p encoding/decoding of any length while preserving temporal consistency. Mixed-precision tricks and on-the-fly memory compression keep an 8 GB GPU happy. Apache-2.0 licensing means commercial use, fine-tuning, and further distillation are wide open.

Setup is laughably simple: clone the repo, download weights, run the Gradio demo—three steps and your browser becomes a live studio. For indie filmmakers, educators, and e-commerce marketers, that’s the entire pipeline from script to screen on a single laptop.

Bottom line: [[text](url)](https://www.artany.ai/models/wan-ai) squeezes a 14 B powerhouse onto consumer GPUs, the [[text](url)](https://www.artany.ai/models/wan-ai) duo covers both high-end and thin-and-light rigs, and Wan AI hides the complexity behind a single button. The “everyone’s a director” era of AI video starts today.