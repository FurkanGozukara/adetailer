<!-- SECOURSES:START -->
<div align="center">

# ADetailer for Automatic1111: Auto Face and Hand Fix

**The ADetailer extension that the SECourses Automatic1111 installer sets up: it finds faces, hands and people in an image and repaints them in more detail.**

<a href="https://www.patreon.com/posts/86307255"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers"></a>
<a href="https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [Bing-su/adetailer](https://github.com/Bing-su/adetailer)

ADetailer is the extension by Bing-su for Stable Diffusion web UIs. It detects faces, hands or whole people in a finished image, masks them and inpaints each one again, so small faces come out sharp.

This repository is the copy that the SECourses Automatic1111 1-click installer downloads into the extensions folder, together with ControlNet and Deforum. Forge NEO users get their own copy, [adetailer_Forge_NEO](https://github.com/FurkanGozukara/adetailer_Forge_NEO).

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><img src="https://img.youtube.com/vi/AZg6vzWHOTA/maxresdefault.jpg" width="100%" alt="Make AI Images on Your Own GPU: Stable Diffusion Automatic1111 Install to First Image (2022)"></a><br><a href="https://www.youtube.com/watch?v=AZg6vzWHOTA"><b>Make AI Images on Your Own GPU: Stable Diffusion Automatic1111 Install to First Image (2022)</b></a><br><a href="https://furkangozukara.com/videos/easiest-way-to-install-run-stable-diffusion-web-ui-on-pc-by-using/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><img src="https://img.youtube.com/vi/8Qf4x3-DFf4/maxresdefault.jpg" width="100%" alt="No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)"></a><br><a href="https://www.youtube.com/watch?v=8Qf4x3-DFf4"><b>No GPU? Run Automatic1111 and Every ControlNet Model on a Cheap RunPod Cloud GPU (2024)</b></a><br><a href="https://furkangozukara.com/videos/no-gpu-run-automatic1111-and-every-controlnet-model-on-a-cheap-runpod/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/): Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.
- [RunPod Storage Network Volume Tutorial With Automatic1111 & ControlNet](https://furkangozukara.com/apps/runpod-storage-network-volume-tutorial-with-automatic1111-controlnet/): RunPod Storage Network Volume tutorial: permanent storage you can mount on any GPU, plus the latest Automatic1111 with all ControlNet models and InstantID.

## 🧩 Related SECourses apps and posts

- **[Stable Diffusion WebUI Forge NEO: 1-Click Installer for Windows & Cloud](https://www.patreon.com/posts/138694680)**: Forge NEO is the up-to-date, maintained Forge Web UI; the installer sets it up with Torch 2.13.0, CUDA 13 and precompiled xFormers and Flash Attention. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-neo-1-click-installer-for-windows-cloud/))
- **[Stable Diffusion WebUI Forge Classic: 1-Click Maintained Automatic1111](https://www.patreon.com/posts/138680643)**: Forge Classic is the up-to-date, maintained Automatic1111 Web UI; its smart launcher adds GPU-specific optimization flags automatically. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-classic-1-click-maintained-automatic1111/))

## ❓ Questions and answers

**How do I install ADetailer in Automatic1111?**

The 1-click installer in the [Automatic1111 post on Patreon](https://www.patreon.com/posts/86307255) sets up Automatic1111 with ADetailer, ControlNet and Deforum on Windows, RunPod and Massed Compute.

**What does ADetailer do?**

It detects faces, hands or people in a generated image and inpaints each of them again at a higher level of detail.

**Should I use Automatic1111 or Forge NEO?**

Automatic1111 is old. SECourses recommends the maintained [Forge NEO](https://www.patreon.com/posts/138694680), whose installer also includes ADetailer.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

# 1 Click Installer for Automatic1111 SD Web UI, SDXL, ControlNet, All ControlNet Models, Full xFormers and Latest Libraries Support for RTX 5000 Series GPUs and All Other GPUs With Torch 2.8 and CUDA 12.9

## https://www.patreon.com/posts/86307255

## This repo is only made for SECourses Patreon Members use Above Link to Install

[Patreon exclusive posts index](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Patreon-Posts-Index.md) *to find our scripts easily,* [Patreon scripts updates history](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Generative-AI-Updates-And-News.md) *to see which updates arrived to which scripts and amazing* [Patreon special generative scripts list](https://github.com/FurkanGozukara/Stable-Diffusion/blob/main/Amazing-Generative-AI-Scripts.md) *that you can use in any of your task.*

*Join discord to get help, chat, discuss and also tell me your discord username to get your special rank :* [SECourses Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388)

*Please also Star, Watch and Fork our* [Stable Diffusion & Generative AI](https://github.com/FurkanGozukara/Stable-Diffusion) *GitHub repository and join our* [Reddit subreddit](https://www.reddit.com/r/SECourses/) *and follow me on* [LinkedIn](https://www.linkedin.com/in/furkangozukara/) *(my real profile)*

**=======**

Latest installer zip file : https://www.patreon.com/posts/86307255

*   I have forked the official and latest version of Automatic1111 : [https://github.com/AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
    *   ADetailer : [https://github.com/Bing-su/adetailer](https://github.com/Bing-su/adetailer)
    *   ControlNet : [https://github.com/lllyasviel/ControlNet](https://github.com/lllyasviel/ControlNet)
    *   Installation process is now way faster than before
*   Automatic1111 is very old but there is still people demanding and using it so here it is
    *   But I would recommend still up-to-date developed NEO
        *   Classic : [https://www.patreon.com/posts/138680643](https://www.patreon.com/posts/138680643)
        *   Forge Web UI NEO : [https://www.patreon.com/posts/138694680](https://www.patreon.com/posts/138694680)
*   Then modified all of them with minimal amount to make them work with latest GPUs and xFormers
    *   Now our installer and apps supports starting from RTX 1000 series to RTX 5000 series including cloud GPUs like H100, B200, RTX PRO 6000 etc
    *   Making them work with newest libraries were so hard but now we are using Torch 2.8, CUDA 12.9, xFormers 0.33
*   The installer will install ADetailer and ControlNet by default but you have to download ControlNet models manually or run Windows_Optional_Download_ControlNet_Models.bat file after install
*   Default Sampler set to UniPc and default steps count set to 40
*   Tested on RTX 5090 and works perfect and amazingly fast with xFormers
*   The app will start with xFormers by default both on Linux (MassedCompute and RunPod) and Windows
    *   On MassedCompute and RunPod it will also auto start with Gradio live share to access from your computer
*   Put Stable Diffusion models into stable-diffusion-webui\models\Stable-diffusion
*   ControlNet models into stable-diffusion-webui\extensions\sd-webui-controlnet\models
*   The app won't download any model like before when you first time start and you can start the app without loading any model - this was not possible before i fixed both

### **Windows Requirements**

*   Python 3.10, FFmpeg, CUDA 12.9, cuDNN 9.12 , C++ tools and Git
*   If it doesn't work make sure to below tutorial and install everything exactly as shown in this below tutorial
*   [https://youtu.be/DrhUHnYfwC0](https://youtu.be/DrhUHnYfwC0)

### **How To Install and Use:**

### **Windows:**

*   Just run Windows_Install_or_Update.bat
*   Then run Windows_Start_Automatic1111_Web_UI.bat

### **Massed Compute (Recommend Cloud) :**

*   Please register via this link : [https://vm.massedcompute.com/signup?linkId=lp_034338&sourceId=secourses&tenantId=massed-compute](https://vm.massedcompute.com/signup?linkId=lp_034338&sourceId=secourses&tenantId=massed-compute)
    *   Use our coupon SECourses
    *   Our coupon works on all GPUs now
        *   RTX 6000 PRO has amazing price and speed but you can use like RTX A6000 ADA or L40S as well
        *   Full details here : [https://www.patreon.com/posts/26671823](https://www.patreon.com/posts/26671823)
    *   Then select our image SECourses from Creator dropdown
    *   Then follow Massed_Compute_Instructions_READ.txt
    *   Same as my any other Massed Compute installer script
    *   Example tutorial for learn how to install and use Massed Compute
        *   (Starts at 12:58) : [https://youtu.be/KW-MHmoNcqo?si=G1WbG-Qw4ujWvOtG&t=778](https://youtu.be/KW-MHmoNcqo?si=G1WbG-Qw4ujWvOtG&t=778)

### **RunPod (Cloud):**

*   Please register via this link : [https://get.runpod.io/955rkuppqv4h](https://get.runpod.io/955rkuppqv4h)
    *   Then follow Runpod_Instructions_READ.txt
    *   Same as my any other RunPod installer script
    *   Use the template written in Runpod_Instructions_READ.txt file
    *   Example tutorial for learn how to install and use RunPod
        *   (starts at 22:03) : [https://youtu.be/KW-MHmoNcqo?si=QN8X8Sjn13ZYu-EU&t=1323](https://youtu.be/KW-MHmoNcqo?si=QN8X8Sjn13ZYu-EU&t=1323)


<img width="3840" height="5043" alt="screencapture-127-0-0-1-7860-2025-11-27-00_41_48" src="https://github.com/user-attachments/assets/c0d940d9-a45b-4f18-a703-12b51cd85c85" />

<img width="3842" height="4524" alt="screencapture-127-0-0-1-7860-2025-11-27-02_14_26" src="https://github.com/user-attachments/assets/4cdf18da-4c05-4c9e-9434-9de24724996a" />

<img width="1776" height="1048" alt="modelss" src="https://github.com/user-attachments/assets/a5c1de27-9d67-435d-b579-865c711ca1c4" />

<img width="2000" height="2064" alt="supported" src="https://github.com/user-attachments/assets/684655a5-86b3-4bef-bff9-e02dd16eaf2d" />


