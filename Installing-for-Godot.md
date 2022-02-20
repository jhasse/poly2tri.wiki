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

Clone the cpp submodule, change the 3.x to your Godot version:

    git submodule add -b 3.x https://github.com/godotengine/godot-cpp
    cd godot-cpp
    git submodule update --init

Create an api.json

    <path to godot> --gdnative-generate-json-api api.json

And move it to your godot project's root.

Compile the module with scons:

    scons platform=linux generate_bindings=yes bits=64 use_custom_api_file=yes custom_api_file=<path to project root>/api.json -j$(nproc)