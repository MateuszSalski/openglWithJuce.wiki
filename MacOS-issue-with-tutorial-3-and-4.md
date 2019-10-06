This fork was created to track issue with tutorial 3 and 4 on macOs.

## Issue description

On macOs tutorial 3 and 4 looks wrong:

## Expected result

## Findings

I have added logging of translated shaders and they look like this:
```
---- Translated vertex shader -----
#version 150
in vec3  aPos;
in vec3  aColor;
in vec2  aTexCoord;


out vec3 ourColor;
out vec2 ourTexCoord;
void main()
{
	ourColor = aColor;
	ourTexCoord = aTexCoord;


	gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
}


---- Translated fragment shader -----
#version 150
out  vec4 fragColor;
uniform float mixValue;
uniform sampler2D ourTextureBox;
uniform sampler2D ourTextureFace;

in vec3 ourColor;
in vec2 ourTexCoord;

void main()
{

	//FragColor = vec4(ourColor.r, ourColor.g, ourColor.b, 1.0) + uniformColor;
	//FragColor = texture(ourTextureBox, ourTexCoord);

	fragColor = mix(texture(ourTextureBox, ourTexCoord), texture(ourTextureFace, ourTexCoord), mixValue) + vec4(ourColor, .5);
}
```