# Installing for Godot 3.x
[Work in Progress]


## Prerequisites

* a Godot 3.x executable ([https://godotengine.org/download/linux](https://godotengine.org/download/linux))
* a C++ compiler (`sudo apt install cmake`)
* SCons as a build tool (`python3 -m pip install scons`)


We will be following [gdnative_cpp_example Godot guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdnative/gdnative_cpp_example.html).

## Go to your Godot project, run

(If it is not a git repo)

    git init

Clone the cpp submodule:

    git clone --recursive -b 3.x https://github.com/godotengine/godot-cpp

Create an api.json

    <path to godot> --gdnative-generate-json-api api.json

And move it to your godot project's root.

Compile the module with scons:

    scons platform=linux generate_bindings=yes bits=64 use_custom_api_file=yes custom_api_file=<path to project root>/api.json -j$(nproc)

## Create a few files:

Create `<project path>/godot-cpp/gdexample.h`:

```cpp
#ifndef GDEXAMPLE_H
#define GDEXAMPLE_H

#include <Godot.hpp>
#include <Sprite.hpp>

namespace godot {

class GDExample : public Sprite {
    GODOT_CLASS(GDExample, Sprite)

private:
    float time_passed;

public:
    static void _register_methods();

    GDExample();
    ~GDExample();

    void _init(); // our initializer called by Godot

    void _process(float delta);
};

}

#endif
```

Create `<project path>/godot-cpp/gdexample.cpp`:
```cpp
#include "gdexample.h"

using namespace godot;

void GDExample::_register_methods() {
    register_method("_process", &GDExample::_process);
}

GDExample::GDExample() {
}

GDExample::~GDExample() {
    // add your cleanup here
}

void GDExample::_init() {
    // initialize any variables here
    time_passed = 0.0;
}

void GDExample::_process(float delta) {
    time_passed += delta;

    Vector2 new_position = Vector2(10.0 + (10.0 * sin(time_passed * 2.0)), 10.0 + (10.0 * cos(time_passed * 1.5)));

    set_position(new_position);
}
```

Create `<project path>/godot-cpp/gdlibrary.cpp`:
```cpp
#include "gdexample.h"

extern "C" void GDN_EXPORT godot_gdnative_init(godot_gdnative_init_options *o) {
    godot::Godot::gdnative_init(o);
}

extern "C" void GDN_EXPORT godot_gdnative_terminate(godot_gdnative_terminate_options *o) {
    godot::Godot::gdnative_terminate(o);
}

extern "C" void GDN_EXPORT godot_nativescript_init(void *handle) {
    godot::Godot::nativescript_init(handle);

    godot::register_class<godot::GDExample>();
}
```

## Build stuff

In `godot-cpp` run:
    scons platform=linux