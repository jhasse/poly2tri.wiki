# Installing for Godot 3.x
[Work in Progress]


https://docs.godotengine.org/en/stable/tutorials/scripting/gdnative/gdnative_cpp_example.html

## Go to your Godot project, run

(If it is not a git repo)

    git init

Clone the cpp submodule, change the 3.x to your Godot version:

    git submodule add -b 3.x https://github.com/godotengine/godot-cpp
    cd godot-cpp
    git submodule update --init