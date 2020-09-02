There are bound to be some easter eggs, each which are hidden within the game.

# Title Screen - Low Pass
When you first launch the game, you'll see a brand new title screen which displays the sliders on the top. However, you can use the last slider to adjust the lowpass filter.

# Intro Sound FX - Clicking on the Bars
In the title screen, the bars on the right hand side make a sound effect. However, if you were to record that sound, extract the audio, and adjust the speed, you would notice that the click sound is actually the same sound used for the intro which plays before the title screen. As it turns out, one sound can be sped up dramatically to make another.

# Game Over screen - Dramatic music
Yeah, I know. A game over sucks, but with failures come a mystery that can be solved easily. In fact, the music from one of the tracks was reused for the game over screen, except only that the pitch was decreased for dramatic effect. Seems having a bunch of fragments shattered to signify the amount of power a single disk can have might actually signify the power that was used for the game's development. TeknoAXE, this is for you.

# I'm Everywhere - Background Shader
A huge thanks for Jacksepticeye for inspiring me to make this. I found the original soundtrack for the outro and figured, "Why not just make a rhythm game? I could just make it free, and release it as a Google Drive download." And then, the game has been finished.

# Shaders - Sampler2D Size Uniform
Each image imported has a _image suffix, but did you know there's a _size suffix as well. After importing an image, use uniform vec2 imagename_size and replace imagename with the filename of the image (without the .png).