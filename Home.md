#jquery.smartImage
This plugin is mostly useful when you want to show an image on the webpage which is still not ready or getting processed on the server side but you know it will be available very soon. Instead of displaying a broker image, this plugin displays a place holder image till the image on the server side is available. Once the image is available, this plugin display the available image.

# Installation
Include jquery.smartImage plugin

    <script type="text/javascript" src="js/jquery.smartImage.min.js"></script>

Invoke jquery.smartImage plugin on your image using selector.

    $('#myImage').smartImage({
	"load-image": 'images/available.jpg',
	"place-holder": 'images/loading.png',
	"error-image": 'images/unavailable.jpg',
	"retry-max": 5,
	"retry-delay": 5000
    });

# License
This is licensed under the Apache License, Version 2.0: http://www.apache.org/licenses/LICENSE-2.0