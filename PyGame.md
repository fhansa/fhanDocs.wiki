# Install pyGame
sudo apt-get install libsdl-ttf2.0-0

python3 -m pip install -U pygame 

> #install dependencies

> sudo apt-get install git python3-dev python3-setuptools python3-numpy python3-opengl \
>     libsdl-image1.2-dev libsdl-mixer1.2-dev libsdl-ttf2.0-dev libsmpeg-dev \
>     libsdl1.2-dev libportmidi-dev libswscale-dev libavformat-dev libavcodec-dev \
>     libtiff5-dev libx11-6 libx11-dev fluid-soundfont-gm timgm6mb-soundfont \
>     xfonts-base xfonts-100dpi xfonts-75dpi xfonts-cyrillic fontconfig fonts-freefont-ttf libfreetype6-dev

> Grab source
> sudo apt-get install mercurial 
> hg clone https://bitbucket.org/pygame/pygame

> # Finally build and install
> cd pygame
> python3 setup.py build
> sudo python3 setup.py install

## Flick
[https://github.com/PiSupply/Flick](https://github.com/PiSupply/Flick)
For python lib:
> cd Flick/flicklib/library
> sudo python setup.py install

## Python using framebuffer 
>         disp_no = os.getenv("DISPLAY")
>         if disp_no:
>             print "I'm running under X display = {0}".format(disp_no)
>         
>         # Check which frame buffer drivers are available
>         # Start with fbcon since directfb hangs with composite output
>         drivers = ['fbcon', 'directfb', 'svgalib']
>         found = False
>         for driver in drivers:
>             # Make sure that SDL_VIDEODRIVER is set
>             if not os.getenv('SDL_VIDEODRIVER'):
>                 os.putenv('SDL_VIDEODRIVER', driver)
>             try:
>                 pygame.display.init()
>             except pygame.error:
>                 print 'Driver: {0} failed.'.format(driver)
>                 continue
>             found = True
>             break
>     
>         if not found:
>             raise Exception('No suitable video driver found!')
        
