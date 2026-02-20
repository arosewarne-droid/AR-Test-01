# Hello World AR 1-1

Brief example to display a simple "Hello World AR 1-1" in a browser using A-Frame + AR.js.

## Prerequisites
- Mobile device or webcam
- HTTPS or localhost

## Quick start (index.html)
```html
<!doctype html>
<html>
<head>
    <meta charset="utf-8">
    <title>Hello World AR 1-1</title>
    <script src="https://aframe.io/releases/1.4.0/aframe.min.js"></script>
    <script src="https://jeromeetienne.github.io/AR.js/aframe/build/aframe-ar.js"></script>
</head>
<body style="margin:0;overflow:hidden;">
    <a-scene embedded arjs>
        <a-text value="Hello World AR 1-1"
                        align="center"
                        color="#FFFFFF"
                        position="0 0 -2"
                        width="4"></a-text>
        <a-camera-static />
    </a-scene>
</body>
</html>
```

## Notes
- Serve over HTTPS or run via localhost.
- Allow camera access when prompted.
- Replace AR backend or assets as needed for your project.