# CLion Compilation Database Indexing Error Reproduction

This repo should help reproduce the compilation database error occurring in [CPP-50040](https://youtrack.jetbrains.com/issue/CPP-50040)

In order to compile this, I am using the `colcon` build tool, as well as cmake. Other than that, there should be basically no additional dependencies.

To open a *working* project, you must

1. run `colcon build`. I am personally running `colcon build --symlink-install --mixin compile-commands ninja clang ccache build-testing-off rel-with-deb-info`,
   after [importing the default mixin repository](https://github.com/colcon/colcon-mixin-repository/#how-to-fetch-the-information), however this *should not*
   cause any difference in behaviour.
2. open the compilation database project (`build/compile_commands.json`)
3. change the project root (though this part is not strictly necessary)

In order to reach the broken state,

1. go into `test-package/CMakeLists.txt`
2. uncomment `include(external/sdl.cmake)`
3. rebuild the project with `colcon build`
4. reimport/reload the compilation database

To then go back to the working state,

1. comment out that line again
2. rebuild the project
3. reload/reimport the compilation database.
4. close & re-open clion
   Sometimes it also gets into a state where closing & re-opening clion does not fix it, so in that case you must delete the `build/.idea` directory, and
   re-open the compilation database.

Note that magic_enum is included as a CPM dependency. The reason for this, as you can comment/uncomment the line in `target_link_libraries` to more easily check
if the project has imported correctly. If it has, then while `main.cpp` is open it will show the correct resolution state for `magic_enum/magic_enum.hpp`.
(i.e. if it's uncommented it will resolve it, if it's commented out then it won't resolve it.)
