# Responsive Images
Responsive Images are images that automatically adapt to different screen sizes and device resolutions to provide a suitable visual experience without breaking the webpage layout.
2. Explanation (Roman Urdu)
Responsive image ka matlab hai image screen ke size ke mutabiq adjust ho.
Agar image ki width 1200px hai aur user mobile par website open karta hai, to image screen se bahar nahi jani chahiye. Usay available space ke andar fit hona chahiye.

## Fluid Images with CSS
img {
    max-width: 100%;
    height: auto;
}
CSS Property	    Meaning
max-width: 100%	    Image container se zyada wide nahi hogi
height: auto	    Image ka original aspect ratio maintain rahega

- Roman Urdu: max-width: 100% image ko parent container ke andar rakhta hai. height: auto image ki height ko proportionally adjust karta hai, jis se image stretch nahi hoti.

Lab explanation:
- width: 90% gives the image container a fluid width.
- max-width: 800px prevents it from growing beyond 800px.
- max-width: 100% prevents the image from overflowing its parent.
- height: auto preserves the image's proportions.

# Responsive Image Resolution: srcset and sizes
The srcset attribute allows the browser to choose from multiple image files with different resolutions, while the sizes attribute tells the browser how much space the image is expected to occupy at different viewport widths.
2. Roman Urdu Explanation
Socho aapke paas aik hi image ki 3 versions hain:
- small.jpg — 500 pixels
- medium.jpg — 1000 pixels
- large.jpg — 1500 pixels
Browser available screen size aur image display requirements ko dekh kar suitable image select kar sakta hai.
Is se different devices par suitable image resolution load karne mein madad milti hai.
<img src="small.jpg"
     srcset="small.jpg 500w,
             medium.jpg 1000w,
             large.jpg 1500w"
     sizes="(min-width: 1024px) 33vw, 100vw"
     alt="Responsive Hero Image">

# Understand Each Attribute
Attribute/value    	Purpose
src             	Fallback/default image
srcset	            Provides multiple image candidates
500w	            Declares the image's intrinsic width as 500 pixels
1000w	            Declares the image's intrinsic width as 1000 pixels
1500w	            Declares the image's intrinsic width as 1500 pixels
sizes	            Describes the expected rendered image width
33vw	            33% of the viewport width
100vw	            100% of the viewport width
alt	                Alternative text for the image

Important: w in 500w is a width descriptor. It does not mean 500% width.

## Understand the sizes condition
sizes="(min-width: 1024px) 33vw, 100vw"
It means:
- If viewport width is at least 1024px, the image is expected to occupy 33% of viewport width.
- Otherwise, the image is expected to occupy 100% of viewport width.
Roman Urdu: Desktop par browser ko bataya ja raha hai ke image screen ka approximately one-third space legi. Is condition ke ilawa image full viewport width occupy karegi.


# Difference Between Fluid Images and Responsive Resolution
## Fluid Images	                Responsive Resolution
Uses CSS	                    Uses HTML attributes
max-width: 100%	                srcset and sizes
Prevents overflow	            Helps browser select an appropriate image resolution
Adjusts displayed dimensions	Offers multiple image file choices

Exam point: Fluid images and responsive image resolution solve related but different problems.

Q1. What are Responsive Images?

Responsive Images adapt to different screen sizes and device resolutions to provide a suitable visual experience.

Q2. What is the purpose of max-width: 100%?

It prevents an image from becoming wider than its parent container.

Q3. Why do we use height: auto?

It maintains the original aspect ratio of an image.

Q4. What is the purpose of srcset?

It provides multiple image sources with different intrinsic widths so the browser can select an appropriate image.

Q5. What is the purpose of sizes?

It tells the browser the expected rendered width of an image at different viewport sizes.

Q6. What does 100vw mean?

It represents 100% of the viewport width.

Q7. What does 33vw mean?

It represents 33% of the viewport width.