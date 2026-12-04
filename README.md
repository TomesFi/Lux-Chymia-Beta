## RAW photo processor and Film conversion app for macOS.

Lux Chymia is a full fledged RAW image processing application, which is especially suited for creating film simulations, but is by no means limited to film looks. It offers many advanced adjustments missing in most other RAW processors and some not seen anywhere else, and is equipped with the latest Apple RAW 9 processing for greatly improved high ISO performance.

You can use LUTs for processing your photos, with advanced adjustments for them (such as separating color and contrast information from LUT and adjusting them separately).

Includes film negative conversion tools for processing scanned film.

Lux Chymia is expandable with your custom image processing adjustments, which you can easily create using AI. You are only limited by your own imagination!

<img width="1465" height="1257" alt="Screenshot 2026-12-01 at 23 42 15" src="https://github.com/user-attachments/assets/392aa870-cc42-47a3-b706-623f2c0f72a3" />


___________
### This beta is not signed with an Apple Developer ID or notarized by Apple, so macOS may block it before you give it permission.
<details>
<summary>Click for instructions</summary>
  
  1. Unzip the download, move **Lux Chymia Beta v0.1** to your **Applications** folder, and double-click it.

  2. If macOS says Apple could not verify the app, dismiss the warning without moving the app to the Trash.

  3. Open **System Settings → Privacy & Security** and scroll down to **Security**. Find the message about Lux Chymia being blocked and click **Open** or **Open Anyway**.

  4. Confirm **Open Anyway** if prompted, and enter your Mac login password if asked.

You can now open this copy of Lux Chymia normally. This makes an exception for this app only; you don’t need to disable Gatekeeper or run any Terminal commands.

If you don’t see the button, try opening the app once more, then return to **Privacy & Security**. The option is available for about an hour after a blocked launch.

</details>

## Editing tools

Lux Chymia comes with standard RAW processing adjustments, but also many more advanced ones, such as:

- Exposure zone for adjusting exposure in 10 luminance zones instead of just the usual whites, highlights, shadows and blacks. Combining their ease of use and precision of curves.
- Advanced color grading of highlights, midtones and shadows with WB and tint, contrast and saturation boost besides the typical hue with its saturation and luminance settings.
- RGB channel balance with color density, sensitivity and hue for more precise color calibration and film emulations.
- Microcontrast of different color channels adjusts texture/clarity slightly differently, allowing you to fine tune texture/clarity a lot more precisely than typically.
- Diffusion filter emulation with contrast slider, which allows adjusting between normal diffusion and black mist filter looks.
- Halation emulation with extremely precise tuning. Save halation specific presets.
- Film grain engine, which uses math and proprietary code, and not just typical simple overlays for more realistic film grain look. Film grain also has a setting to rebuild the pixels out of grain for further realism, to make it look like image is made out of film grain and not digital pixels.

<details>
<summary>Click to see all standard editing tools</summary>
 
<img width="286" height="1244" alt="Screenshot 2026-12-01 at 19 40 32" src="https://github.com/user-attachments/assets/493ccdf1-a24e-4271-95bd-08231533e19c" />
 
<img width="283" height="768" alt="Screenshot 2026-12-01 at 19 41 12" src="https://github.com/user-attachments/assets/c53f1411-db25-44a7-b05d-8bb1b5ab78fc" /> 
 
<img width="286" height="959" alt="Screenshot 2026-12-01 at 19 41 26" src="https://github.com/user-attachments/assets/47bf561e-5bbe-4023-bb1b-6323e7d2aed2" />
 
<img width="289" height="898" alt="Screenshot 2026-12-01 at 19 41 58" src="https://github.com/user-attachments/assets/18c63e4a-f60f-4440-b13b-5a99f76a0248" /> 
 
<img width="287" height="584" alt="Screenshot 2026-12-01 at 19 42 09" src="https://github.com/user-attachments/assets/650d8e80-4716-46aa-a623-4b6e71f4b11b" />
 
<img width="284" height="710" alt="Screenshot 2026-12-01 at 19 42 40" src="https://github.com/user-attachments/assets/eba89e96-a86d-4231-be7d-834087ba3e2e" /> 
 
<img width="283" height="926" alt="Screenshot 2026-12-01 at 19 42 54" src="https://github.com/user-attachments/assets/ba60354e-151b-42c3-a2f6-4aa074bf557a" />
 
<img width="295" height="751" alt="Screenshot 2026-12-01 at 19 43 08" src="https://github.com/user-attachments/assets/1b747789-024f-4033-a88c-8ff69f478666" />

</details>


## Build your own adjustment extensions easily with AI

You can write a custom Metal kernel (math and code behind adjustments) in the Extension Builder, either with Ai that supports local MCP server connection or code the kernels by hand. You can also combine existing adjustments without writing new kernel code for them.

For example ask AI for bleach bypass emulation with separate saturation and contrast sliders, or to create an emulation of specific film stock that you can fine tune with multiple sliders. Or do that for multiple film stocks and combine their adjustments. Or make whatever type of image processing you can imagine.
 
<img width="1674" height="1243" alt="Screenshot 2026-12-01 at 19 19 04" src="https://github.com/user-attachments/assets/44297da7-788b-499d-978d-0a0f7b2a85dd" />

Because the MCP server on Lux Chymia runs locally and is not exposed to internet, some AI services that have MCP capability cant connect to the server. 

Tested working on Claude Desktop, ChatGPT Codex and Proton Lumo AI, and should work with any that connect to MCP locally.


## LUTs

You can add LUTs (.cube Look Up Tables) to your photos, which are more commonly used for videography, and open up a whole new world of easy to add filters to your photographs. LUT adjustments allow you to separate color part from contrast part of LUT to fine tune them and to make LUTs made for Log video fit photos better.

LUT adjustments include S-Log 1, 2 and 3 compensation control, so that you can make your photo look like S-Log video footage before applying LUTs to make S-Log specific LUTs work better on your photographs.

You can find plenty of free LUTs on internet, or use ones that you have bought. Just be aware that some you might find free on internet are not as good as paid ones and might not look ideal on photos.


## Masks

- Draw masks with brush, gradient and ellipses.
- Luminance range masks allow to easily mask different luminance ranges; shadow, midtones and highlights. You can also add different LUTs to different luminance areas.
- Saliency mask uses small local AI model to detect where eyes are drawn and mask that area, separating object saliency and general saliency.
- Subject detection mask for automatically masking people, animals and other subjects and objects, it uses Apples small local AI for the selections.

Masks have all the normal adjustments for them, as well as your own extensions.



## Process scanned film

Film mode allows processing scanned film. It handles color negatives, black-and-white negatives and E-6 slide film. You can save your own film conversion presets separate from general photo presets.
 
<img width="1640" height="1377" alt="Screenshot 2026-12-01 at 19 36 22" src="https://github.com/user-attachments/assets/2b27b52d-077f-4038-b39a-e9cbf9a597a3" />


## Apple RAW 9 engine for supported cameras

Substantial improvement of high ISO images by fusing demosaic and denoise into one step applied automatically, removing great amount of noise while keeping fine detail and color accuracy. Making even extremely high ISO like 51200 on older cameras usable, and not suffer from typical plasticky look of AI noise removal.

High ISO noise comparison in Apple RAW 9
 
<img width="927" height="521" alt="Screenshot 2026-12-01 at 12 35 41" src="https://github.com/user-attachments/assets/f56e4f86-2707-4b01-aa6e-33900b10aea3" />
 
<img width="925" height="522" alt="Screenshot 2026-12-01 at 12 36 05" src="https://github.com/user-attachments/assets/4ffd4335-6b8e-4b7e-9d97-7a35bbece464" />
 


Fine textures and detail come out crisper even with less extreme ISO values.

<img width="927" height="526" alt="Screenshot 2026-12-01 at 12 36 52" src="https://github.com/user-attachments/assets/5e393012-4f8f-4e01-aa06-1a602526cf2d" />
 
<img width="926" height="526" alt="Screenshot 2026-12-01 at 12 37 56" src="https://github.com/user-attachments/assets/04125e9e-e5dc-4450-84e4-c4235e41b6ec" />
 
(Sample images from Apple)


Cameras that are not supported by RAW 9 use older supported Apple RAW engine.

Unofficial list of RAW 9 supported cameras:

https://www.gentlemencoders.com/extended-raw/raw9.html

Official list of all Apple RAW supported cameras (not just RAW 9):

https://support.apple.com/en-us/127493


## Requirements

Apple silicon (m-series chip) and macOS 27 or later.


## Beta notes (things to improve for future releases)

Halation currently has bit too many adjustments and can be tricky to nail down to look good, but getting the settings right results in very realistic halation emulation. I need to combine some of the sliders, adjust their ranges etc to make it easier to use.

Film grain also currently has bit too many adjustments and can easily turn ugly if you change the wrong settings. But defaults are set to look good and adjustments that you need to be careful with are hidden behind advanced settings, so be careful if fine tuning the advanced film grain settings. The normally exposed Amount, Size, Saturation (amount of color grain) and highlight amount should offer all you really need to adjust.

Film grain currently adds some saturation and reduces brightness a bit, but does it in very filmic fashion. You should be aware of this and might want to compensate some other adjustments after applying film grain, or simply apply the film grain first.

Film grain currently lacks dedicated sharpening of the grain, but Sharpen is applied after film grain. To make the grain more distinct without making it larger or increasing the amount, increase Sharpen rather than Grain Size and Amount.

Some adjustment ranges might not be tuned perfectly.

Advanced color adjustments (Luma Saturation, Color Density and Chrome Blue) might create unwanted color artifacts on some images with specific colors. With some images the effects might be very strong and for others barely noticeable. Be careful and look at the details around the image when adjusting them to avoid this.

Subject detection, saliency and luminance range masks lack brushing to add or remove from them.

No histogram at the moment.

No crop reset.

Lens correction is currently quite limited to what Apple offers, and they dont list all cameras and lenses that do offer it. I plan on adding wider support for more lens correction profiles at some point. Lens correction toggle is greyed out for unsupported camera/lens combinations.

No “Open in” other apps or “Open in Lux Chymia” for files from finder.

____________________

If you have questions, comments or what ever to say about the app, the repo includes a discussion section (also use these for bug reports), or you can comment on the Reddit post https://www.reddit.com/u/TomesFi/s/Xqfx2XXaas 
