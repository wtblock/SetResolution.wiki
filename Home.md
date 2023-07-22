# Welcome to the SetResolution wiki!

While scanning my father's published books which have been out-of-print for decades, I noticed a pattern on some of the printed pages after publishing to Kindle Direct Publishing called Moiré Interference Pattern. The scans are picking up a dot pattern in the original book images which are interfering with the printer's own patterns:

![image](https://github.com/wtblock/SetResolution/assets/44687173/b1026114-b190-49ba-b164-cb05ad18e44f)

Here is the image with the pattern removed:

![image](https://github.com/wtblock/SetResolution/assets/44687173/e1b6749a-d758-42e5-9128-aeb53d67b8b1)

To correct the problem, I rescanned the pages with images at a higher resolution, cropped out the images, ran a blur filter on the images to remove the dot pattern, and overlaid the new images over the old images. 

For some reason, the editor I used to do the blur filter, was changing the resolution of the images to 96 DPI from the original 350 DPI. The pixel width and height (2108x3155) were not changed, so the PDF conversion was seeing a much larger page size (22x32.9 inches) than was originally scanned (6x9 inches).  

I wrote this program to quickly change all the pages back to the original resolution of 350 DPI. Here is a fragment of the original problem:

![image](https://github.com/wtblock/SetResolution/assets/44687173/97d13006-ecda-4fd9-b820-cc09100db693)

Here is the command line to correct the resolution of the images and resulting output:

![image](https://github.com/wtblock/SetResolution/assets/44687173/76259d8c-4d5a-4f75-94e1-dc0a460a1337)

Here is the "Corrected" folder after running the program:

![image](https://github.com/wtblock/SetResolution/assets/44687173/f915cd85-1c06-4232-b88a-c685109e3adc)

The only property affected is the "Horizontal Resolution" (last column) and the "Vertical Resolution" (not shown). Both were changed from 96 DPI to 350 DPI.