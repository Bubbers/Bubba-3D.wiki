Rendering your first mesh
=========================

We begin with setting up a base structure with main method
and some includes that we are going to use.
```cpp
#include <GL/glew.h>
#include <GL/freeglut.h>
#include <PerspectiveCamera.h>
#include <StandardRenderer.h>
#include <Scene.h>
#include <GameObject.h>
#include "ShaderProgram.h"
#include "Window.h"
#include "Renderer.h"
#include "ResourceManager.h"
#include "constants.h"

Renderer *renderer;

const int SCREEN_WIDTH = 640;
const int SCREEN_HEIGHT = 480;
```

Camera
------
Then we add a function for setting up the camera.
The perspective camera works by capturing everything inside a pyramid
starting at the camera position and the middle of the base residing in the
"look-at" position. The width and height is defined by the field of view
together with the aspect ratio.
```cpp
Camera *camera;
static const float3 UP_VECTOR = make_vector(0.0f, 1.0f, 0.0f);
void setupCamera() {
  camera = new PerspectiveCamera(
               make_vector(10.0f, 10.0f, 10.0f), // Camera position
               make_vector(0.0f, 0.0f, 0.0f),    // Look-at
               UP_VECTOR,                        // Reference vector
               45,                               // Field of view in degrees
               float(SCREEN_WIDTH) / float(SCREEN_HEIGHT), // aspect ratio
               0.1f,                             // Near clip
               50000.0f);                        // Far clip
}
```

Loading the mesh
----------------
In Bubba-3D everything bit of game logic and all rendering is done via `GameObject`s.
`GameObject`s represent entities in the game that has a model matrix and `Component`s that
execute things. Components are class instances with a specific purpose that are attached to
`GameObject`s in order to give the `GameObject`s meaning. An example of such a `Component` is
`StandardRenderer` which we will use in this tutorial to render our mesh.

The constructor for `StandardRenderer` takes three parameters:
1. The mesh that shall be renedered at the `GameObject`s position.
2. A reference to the `GameObject` it will be attached to.
3. A shader to use while rendering.

When `StandardRenderer` is created and attached to the `GameObject`, player in this case, the
`GameObject` is ready to be inserted into the scene. As the mesh will cast shadows we do this by
calling `addShadowCaster( ... )` on the `Scene` object. If the mesh were transparent we would call
`addTransparentObject( ... )` instead.

```cpp
GameObject *player;
Scene scene;

void loadMeshes() {
  /* Shader setup done once for all meshes that use it */
  ShaderProgram* standardShader = ResourceManager::getShader(SIMPLE_SHADER_NAME);

  /* Load player mesh and attach it to the player GameObject */
  Mesh *playerMesh = ResourceManager::loadAndFetchMesh("../meshes/player.obj");
                                            // references are from the the build folder

  player = new GameObject(playerMesh);
  player->setLocation(make_vector(0.0f, 0.0f, 0.0f));
  StandardRenderer* stdrenderer = new StandardRenderer(playerMesh, player, standardShader);
  player->addRenderComponent(stdrenderer);
  player->setDynamic(true);

  /* Add the player to the scene */
  scene.addShadowCaster(player);
}
```

Main and loop functions
-----------------------

```cpp
void idle(float timeSinceStart,float timeSinceLastCall) {
}

void display(float timeSinceStart,float timeSinceLastCall) {
  renderer->drawScene(camera, &scene, timeSinceStart);
}

void resize(int newWidth, int newHeight) {
  renderer->resize(newWidth, newHeight);
}

int main(int argc, char *argv[]) {
  Window* win = new Window(SCREEN_WIDTH, SCREEN_HEIGHT, "Awesome Bubba-3D Game");

  win->setResizeMethod(resize);
  win->setIdleMethod(idle);
  win->setDisplayMethod(display);

  renderer = new Renderer();
  renderer->initRenderer(SCREEN_WIDTH, SCREEN_HEIGHT);

  loadMeshes();
  setupCamera();

  win->start(60);
  return 0;
}
```