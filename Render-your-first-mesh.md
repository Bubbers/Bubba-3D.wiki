Render window
-------------

```cpp
int main(int argc, char *argv[])
{
  int width  = 640;
  int height = 480;

  renderer = new Renderer(w, h);
  renderer-> setIdleMethod(idle, 60);
  renderer-> setDisplayMethod(display);

  
}

```