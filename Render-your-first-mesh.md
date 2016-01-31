We begin with setting up a base structure with main method
and some includes that we are going to use.
```cpp
#include <GL/glew.h>
#include <GL/freeglut.h>
#include <PerspectiveCamera.h>
#include <StandardRenderer.h>
#include <Scene.h>
#include <GameObject.h>
#include "Renderer.h"
#include "ResourceManager.h"

Renderer *renderer;
const int SCREEN_WIDTH = 640;
const int SCREEN_HEIGHT = 480;

int main(int argc, char *argv[])
{
  /* Defining the initial size of the window */
  renderer = new Renderer(SCREEN_WIDTH, SCREEN_HEIGHT);

  /* Setting what method to call for updating
     the game and how many fps we want to run in*/
  renderer->setIdleMethod(idle, 60);

  /* Setting what method to call for rendering */
  renderer->setDisplayMethod(display);

  loadRWing();

  setupCamera();

  renderer->start();
  return 0;
}
```

Next we define the method for setting up the camera.
This setup will statically look down from above.
```cpp
Camera *camera;
static const float3 UP_VECTOR = make_vector(0.0f, 1.0f, 0.0f);

void setupCamera()
{
float camera_theta = (float) (M_PI / 1.0f);
float camera_phi = (float) (M_PI / 2.6f);
float camera_r = 30.0f;
float camera_target_altitude = 5.2f;

camera = new PerspectiveCamera(
               sphericalToCartesian(camera_theta, camera_phi, camera_r),
               make_vector(0.0f, camera_target_altitude, 0.0f),
               UP_VECTOR, 45, float(SCREEN_WIDTH) / float(SCREEN_HEIGHT),
               0.1f, 50000.0f);
}
```

Now it is finally time to load some meshes and mess around with Game Objects.
```cpp
GameObject *rWing;
Scene scene;

loadRWing()
{
  /* Shader setup done once for all meshes that use it */
  Shader* standardShader = ResourceManager::getShader(SIMPLE_SHADER_NAME);
  standardShader->setUniformBufferObjectBinding(UNIFORM_BUFFER_OBJECT_MATRICES_NAME,
                                                UNIFORM_BUFFER_OBJECT_MATRICES_INDEX);

  /* Load rWing mesh and attach it to the rWing GameObject */
  Mesh *rWingMesh = ResourceManager::loadAndFetchMesh("../scenes/rWing.obj"); 
                                            // references are from the project root

  rWing = new GameObject(rWingMesh, Player);
  rWing->move(make_translation(make_vector(0.0f, 0.0f, 0.0f)));
  rWing->addRenderComponent(new StandardRenderer(rWingMesh, rWing, standardShader));

  /* Add the rWing to the scene */
  scene.shadowCasters.push_back(rWing);
}
```

Finally, we define the idle and display methods.
The idle method is were all the dynamic code in the game gets updated
and the display method is were we draw everything to screen.

```cpp
float timeAtLastDraw = 0.0f;
sf::Clock timeSinceStart;

void idle( int )
{
  float now = timeSinceStart.getElapsedTime().asSeconds();
  float elapsedTime = now - timeAtLastDraw;
  timeAtLastDraw = now;

  /* Make you want a dynamic camera, 
     add code that update the state of the camera here */
}

void display()
{
  renderer->drawScene(camera, &scene, timeAtLastDraw);
}
```