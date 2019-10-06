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

## Solution 1.

One solution would be to write own version of translating functions and use them instead of JUCEs one.
For example:
```
namespace OpenGL33Helpers
{
    String versionString { "#version 330 core" };
    
    /*
     This is modified version of juce::OpenGLHelpers::translateVertexShaderToV3.
     */
    String translateVertexShaderToV3 (const String& code)
    {
#if JUCE_OPENGL3
        if (OpenGLShaderProgram::getLanguageVersion() > 1.2)
        {
            String output;
            
            int numAttributes = 0;
            int last = 0;
            
            for (int p = code.indexOf (0, "attribute "); p >= 0; p = code.indexOf (p + 1, "attribute "))
            {
                output += code.substring (last, p) + "layout(location=" + String (numAttributes++) + ") in ";
                last = p + 10;
            }
            
            output += code.substring (last);
            
            return versionString + "\n" + output.replace ("varying", "out");
        }
#endif
        
        return code;
    }
    
    /*
     This is modified version of juce::OpenGLHelpers::translateVertexShaderToV3.
     */
    String translateFragmentShaderToV3 (const String& code)
    {
#if JUCE_OPENGL3
        if (OpenGLShaderProgram::getLanguageVersion() > 1.2)
            return versionString + "\n"
                   "out " JUCE_MEDIUMP " vec4 fragColor;\n"
                    + code.replace ("varying", "in")
                          .replace ("texture2D", "texture")
                          .replace ("gl_FragColor", "fragColor");
#endif
        
        return code;
    }
};
```

Changes in updateShader method:

```
	int updateShader()
	{
...
        auto translatedVertexShader = OpenGL33Helpers::translateVertexShaderToV3(_strVertex);
        auto translatedFragmentShader = OpenGL33Helpers::translateFragmentShaderToV3(_strFragment);
        
        DBG("---- Translated vertex shader -----");
        DBG(translatedVertexShader);
        
        DBG("---- Translated fragment shader -----");
        DBG(translatedFragmentShader);
        
		if (newShader->addVertexShader(translatedVertexShader)
			&& newShader->addFragmentShader(translatedFragmentShader)
			&& newShader->link())
		{
...
```

## Solution 2.

I have a feeling that solution 1 is not necessarily correct.

https://learnopengl.com uses GLSL 3.3. So maybe also this project should use this version for shaders.
In this case there should be any translation and shaders code should be rewritten to GLSL 3.3.

Disadvantage could be that this code won't work on older GPUs.