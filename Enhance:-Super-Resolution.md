Upscale a low resolution image with better quality than traditional algorithms. This enhancement will upscale your image to 4x its original resolution (e.g., 100x100 -> 400x400).

Max input resolution: 1280x1280

# Example
In this example, the original 4K (2859x4096) image is first downscaled to 1K (715x1024), then upscaled back to 4K.

\* Only a small part of the image is shown below to showcase the algorithm  
\*\* This example was prepared with the ESRGAN model in our old implementation. The new implementation uses the improved Real-ESRGAN model that should provide even better results.

Original in 4K:  
<img width="260" height="260" alt="orig" src="https://github.com/user-attachments/assets/2d50b5f7-3206-4e96-8418-00806e43c1fa" />  
[Open full size image](https://unsplash.com/photos/Hf4Ap1-ef40)

Upscaled with the app (ESRGAN):  
<img width="260" height="260" alt="esrgan" src="https://github.com/user-attachments/assets/45f414c1-e615-43b4-8d35-5260eea136ad" />  
[Open full size image](https://github.com/user-attachments/assets/b7a6e503-638c-4a2a-ba0e-675e4c2891e5)

Upscaled with GIMP (Bicubic):  
<img width="260" height="260" alt="bicubic" src="https://github.com/user-attachments/assets/d7f0dcf6-bda9-4ded-a914-f564363ec034" />  
[Open full size image](https://github.com/user-attachments/assets/d25f28c8-43f1-4df3-8174-6cf17b8ebae3)

Photo by <a href="https://unsplash.com/@heytowner?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">JOHN TOWNER</a> on <a href="https://unsplash.com/s/photos/city?utm_source=unsplash&utm_medium=referral&utm_content=creditCopyText">Unsplash</a>

# Link
Paper: https://arxiv.org/abs/2107.10833  
Project site: https://github.com/nc-photos/Real-ESRGAN
