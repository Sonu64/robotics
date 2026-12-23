# Robotics Repository Revision Guide

This is a map of the substantial learning projects in this repository: what
they teach, how their packages fit together, which files to open, and how to
build, run, and inspect them. It is intended as a calm revision path, not a
checklist to finish in one sitting.

> **Scope:** all `sunbot_*` folders are deliberately left out for now, as
> requested. They contain the in-progress ROS 2 Actions material. Generated
> workspace folders such as `build/`, `install/`, and `log/` are not source
> projects and are not documented file-by-file.

## 1. Start with the repository map

| Area | What it is | How it connects |
|---|---|---|
| [`cpp_for_robotics/`](cpp_for_robotics/) | Standalone C++ learning exercises: language basics, OOP, templates, pointers, and threads. | Builds the C++ knowledge used later in ROS 2 C++ nodes. It is not a ROS package or colcon workspace. |
| [`ros2_crash_course_ws/`](ros2_crash_course_ws/) | Small C++ and Python ROS 2 publisher/subscriber examples. | A separate, minimal colcon workspace for the first pub/sub exercise. |
| [`ros2_ws/`](ros2_ws/) | Main ROS 2 workspace containing C++/Python tutorial nodes, custom interfaces, bringup, TurtleSim, and Cherrybot packages. | The main workspace for the later ROS 2 examples. Build it from this directory, not from the repository root. |
| [`bags/`](bags/) | Recorded ROS 2 bag folders with MCAP data and metadata. | Replay and inspect recorded topic data; bags are not source packages. |
| [`Section4/`](Section4/) | Service concepts and service-interface notes. | Reference material for the service examples under `ros2_ws/src`. |
| [`Mechanics/`](Mechanics/) | Short notes on actuators, moments, and mechatronics planning. | Supporting mechanical/robotics context; independent of the ROS package graph. |
| [`roadmap.md`](roadmap.md) | Future learning roadmap. | Includes topics beyond what the current code demonstrates; treat it as a plan, not proof that every listed topic is implemented here. |
| [`world_setup_guide.md`](world_setup_guide.md) | Explanation of the Depot Gazebo world, model search paths, and ROS-Gazebo topic naming. | Companion to the `red_cherrybot_*` simulation packages. |

There are **two separate colcon workspaces**:

1. `ros2_crash_course_ws` — introductory `cpp_pkg` and `python_pkg`.
2. `ros2_ws` — the larger package collection.

Do not confuse the repository root with a workspace root. In particular, do
not run `colcon build` from the repository root when intending to build one of
these workspaces.

## 2. A gentle revision path

Follow the sections in order if you want to rebuild the mental model:

1. **C++ foundations:** classes, callbacks, references, smart pointers.
2. **ROS graph basics:** nodes, topics, message types, publishers, subscribers.
3. **Request/response:** services, clients, custom `.srv` interfaces.
4. **System configuration:** parameters, YAML, launch files, namespaces, remaps.
5. **Application composition:** the TurtleSim “catch” project and its custom
   message/service flow.
6. **Robot description and simulation:** Xacro/URDF, TF, RViz, Gazebo, and
   `ros_gz_bridge`.
7. **Tooling:** colcon, ROS 2 CLI, `rqt_graph`, and bag record/playback.

You can stop after any section and return later. The same core pattern repeats:
**a package builds an executable; a node creates ROS entities; named topics
carry typed messages; services perform one request/response; launch/config
files assemble and configure nodes.**

## 3. ROS 2 concepts used in this repository

### Nodes, topics, and messages

- A **node** is a running ROS 2 process/component with a name, such as
  `number_publisher` or `turtle_controller`.
- A **topic** is a named communication channel. Publishers send messages;
  subscribers receive them asynchronously. The publisher and subscriber need
  compatible **message types** and compatible QoS.
- A **message** is the typed data structure sent over a topic: for example
  `example_interfaces/msg/Int64`, `geometry_msgs/msg/Twist`, or a custom
  `my_robot_interfaces/msg/HardwareStatus`.
- The `10` argument used by many `create_publisher` and `create_subscription`
  calls is the history depth (keep-last queue depth), not a topic name or a
  guarantee that ten messages are delivered under every condition.
- Topic names are resolved with namespaces and remappings. A source-level name
  like `number` can appear at runtime as `/abcdNS/renamed_number`.

### Services and interfaces

- A **service** is a request/response exchange. Use it for a discrete operation
  such as adding two numbers, resetting a counter, or changing an LED state;
  it is not a streaming channel.
- A `.srv` file has request fields above `---` and response fields below it.
- A **client** waits for or discovers a service and sends a request. In these
  examples, C++ clients use `async_send_request`; Python clients use
  `call_async`. The result arrives through a future/callback.
- A `.msg` file describes one message. A `.srv` file describes a request and
  response. ROS 2 generates language bindings from both; they are not ordinary
  hand-written C++ or Python classes.
- A `.action` is intended for long-running work with feedback and cancellation.
  The action folders are intentionally excluded from this guide for now.

### Parameters, launch, and YAML

- **Parameters** are node-owned configuration values. The code normally
  declares them, reads them, then uses their values (for example
  `robot_name`, `count`, and `timer_period`).
- A **YAML parameter file** selects a node by name/FQN and places values under
  `ros__parameters`. The selector must match the node's runtime name and
  namespace.
- A **launch file** starts multiple nodes and can set names, namespaces,
  parameters, remappings, and included launch files. Python and XML launch
  formats both appear in this repository.
- A **remapping** changes a ROS name without changing the source node. A
  **namespace** provides a shared prefix for relative names.

### Packages and colcon

- A ROS package is a unit of build/install/dependency metadata, usually with
  `package.xml` and either `CMakeLists.txt` (C++) or `setup.py` (Python).
- `colcon build` discovers packages below a workspace's `src/`, builds them in
  dependency order, and writes generated output into `build/`, `install/`, and
  `log/`.
- `source install/setup.bash` makes the workspace's installed packages and
  executables discoverable in the current terminal. Re-source after a build.
- C++ packages generally register executables in CMake and install them under
  `lib/<package>`. Python packages expose commands through `console_scripts` in
  `setup.py` and set their install script directory in `setup.cfg`.
- Interface packages use `rosidl_generate_interfaces` and are dependencies of
  nodes that import/use the generated types.

### QoS (Quality of Service)

The examples mostly use the default ROS 2 QoS profile with a depth of `10`.
QoS controls delivery/history behavior (including reliability and durability);
it is separate from the message type and topic name. If a topic appears to
have a publisher and subscriber but no data flows, check type and QoS as well
as the resolved topic name.

### `rqt_graph`

`rqt_graph` visualizes the **currently running ROS graph**: nodes and their
topic connections. Start the relevant launch file first, then run:

```bash
rqt_graph
```

Use it to answer “which node publishes/subscribes to which topic?” It does not
show message values, service request contents, TF frame geometry, or stopped
nodes. Use `ros2 topic echo`, `ros2 service`, and RViz2/TF displays for those
questions. Graph visibility can be affected by hidden-node/topic filtering in
the rqt_graph view.

## 4. Workspace and command cheat sheet

Replace `jazzy` with the ROS 2 distribution actually installed on the machine.
The repository's simulation notes use Jazzy; the root README says Humble or
later. Open a fresh terminal and source ROS, then source the workspace after
building:

```bash
source /opt/ros/jazzy/setup.bash

# Main workspace
cd ~/Desktop/robotics/ros2_ws
colcon list
colcon build --symlink-install
source install/setup.bash
```

Useful focused builds:

```bash
colcon build --packages-select my_robot_interfaces my_cpp_pkg my_python_pkg
colcon build --packages-up-to turtlesim_catch_them_all
colcon build --packages-select red_cherrybot_description red_cherrybot_bringup
```

`--packages-up-to` builds the selected package and its workspace dependencies.
`--symlink-install` is especially handy for Python and launch/config development;
it does not remove the need to rebuild after changing package/build metadata.
For package lint/tests where dependencies are installed:

```bash
colcon test
colcon test-result --verbose
```

Build the separate crash-course workspace from its own root:

```bash
cd ~/Desktop/robotics/ros2_crash_course_ws
colcon build --symlink-install
source install/setup.bash
```

### ROS 2 CLI checks

```bash
ros2 pkg list
ros2 pkg executables my_cpp_pkg
ros2 node list
ros2 node info /number_publisher
ros2 topic list -t
ros2 topic info /number
ros2 topic echo /number
ros2 topic hz /number
ros2 topic bw /number
ros2 service list -t
ros2 service type /add_two_ints
ros2 interface show my_robot_interfaces/msg/HardwareStatus
ros2 interface show my_robot_interfaces/srv/SetLed
ros2 param list
ros2 param get /number_publisher count
ros2 doctor --report
```

For a small live test (with the matching node/service already running):

```bash
ros2 topic pub --once /number example_interfaces/msg/Int64 "{data: 12}"
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5, b: 7}"
ros2 param set /number_publisher count 100
```

`ros2 param set` changes the parameter value only if the node accepts it; the
node's callback must also update the state/timer that drives behavior.

Run executables and launch files with:

```bash
ros2 run my_cpp_pkg number_publisher
ros2 run my_python_pkg number_counter
ros2 launch my_robot_bringup number_app.launch.xml
ros2 launch turtlegame_bringup turtlegame.launch.xml
ros2 launch red_cherrybot_bringup red_cherrybot_gazebo.launch.xml
```

The exact parameter lookup path depends on the node's runtime name and
namespace. Check `ros2 node list` and `ros2 node info` before assuming a
source-level name is its final name.

### Bag commands

```bash
ros2 bag info bags/number_count_rosbag
ros2 bag play bags/number_count_rosbag
ros2 bag record -o my_recording /number /number_count
```

The repository bags use MCAP storage and include `metadata.yaml`. `ros2 bag
play` republishes recorded messages; it does not recreate the original
publisher node or its internal state.

## 5. Project A — standalone C++ learning path

[`cpp_for_robotics/`](cpp_for_robotics/) contains independent C++ programs,
not ROS nodes. Many are small compile-and-run exercises; no colcon package
metadata is present here.
The workspace-level [`node_oop_template.cpp`](ros2_ws/src/node_oop_template.cpp)
and [`node_oop_template.py`](ros2_ws/src/node_oop_template.py) are reusable
starting points for a class-based ROS 2 node; they are templates, not package
executables themselves.

### Main lesson sequence

| File(s) | Main concepts |
|---|---|
| [`01_hello.cpp`](cpp_for_robotics/01_hello.cpp), [`01_robot_distance.cpp`](cpp_for_robotics/01_robot_distance.cpp), [`02_eigen_example.cpp`](cpp_for_robotics/02_eigen_example.cpp) | First programs, a robotics distance example, and an Eigen example. |
| [`03_standard_namespace_and_strings.cpp`](cpp_for_robotics/03_standard_namespace_and_strings.cpp), [`04_cout_endl_cin.cpp`](cpp_for_robotics/04_cout_endl_cin.cpp), [`05_main_and_command_line_args.cpp`](cpp_for_robotics/05_main_and_command_line_args.cpp) | Namespaces/strings, console input/output, and `main`/command-line arguments. |
| [`06_01_local_vars.cpp`](cpp_for_robotics/06_01_local_vars.cpp), [`06_02_global_vars.cpp`](cpp_for_robotics/06_02_global_vars.cpp), [`06_03_constants.cpp`](cpp_for_robotics/06_03_constants.cpp), [`06_04_moreDtypes_and_float_precision.cpp`](cpp_for_robotics/06_04_moreDtypes_and_float_precision.cpp), [`06_05_printf.cpp`](cpp_for_robotics/06_05_printf.cpp), [`06_06_cin_and_cerr.cpp`](cpp_for_robotics/06_06_cin_and_cerr.cpp), [`06_07_typecasting.cpp`](cpp_for_robotics/06_07_typecasting.cpp), [`06_08_string_stream.cpp`](cpp_for_robotics/06_08_string_stream.cpp), [`06_09_getline.cpp`](cpp_for_robotics/06_09_getline.cpp) | Local/global variables, constants, numeric types and precision, formatted output, `cin`/`cerr`, casts, string streams, and line input. |
| [`07_operators_and_conditionals.cpp`](cpp_for_robotics/07_operators_and_conditionals.cpp), [`08_arrays_vectors_strings.cpp`](cpp_for_robotics/08_arrays_vectors_strings.cpp) | Operators/control flow and common containers/text types. |
| [`09_functions_and_pointers.cpp`](cpp_for_robotics/09_functions_and_pointers.cpp) | Function declaration/definition, distance calculation, pointers, address-of, and dereferencing. |
| [`10_oops1.cpp`](cpp_for_robotics/10_oops1.cpp), [`11_robot.hpp`](cpp_for_robotics/11_robot.hpp), [`11_robot.cpp`](cpp_for_robotics/11_robot.cpp), [`12_some_more_oops.cpp`](cpp_for_robotics/12_some_more_oops.cpp) | Classes, access control, constructors/destructors, static members, method overloading, and class organization across header/source files. |
| [`13_robot_actuators.cpp`](cpp_for_robotics/13_robot_actuators.cpp), [`14_structs.cpp`](cpp_for_robotics/14_structs.cpp), [`15_operator_overloading.cpp`](cpp_for_robotics/15_operator_overloading.cpp) | Abstract actuator interface and polymorphism, structs, and operator overloading. |
| [`16_lambda_in_detail.cpp`](cpp_for_robotics/16_lambda_in_detail.cpp), [`17_lambdas_and_fileio.cpp`](cpp_for_robotics/17_lambdas_and_fileio.cpp), [`18_macros.cpp`](cpp_for_robotics/18_macros.cpp) | Lambda syntax/captures, file I/O with lambdas, and preprocessor macros. [`16_lambda_biography.md`](cpp_for_robotics/16_lambda_biography.md) is supplemental prose. |
| [`19_templates.cpp`](cpp_for_robotics/19_templates.cpp), [`20_templates_playlist_code.cpp`](cpp_for_robotics/20_templates_playlist_code.cpp) | Generic functions/classes; `Vector3d<T>` demonstrates vector operations, dot product, magnitude, and overloaded `+`/`-`. |
| [`21_smart_pointers.cpp`](cpp_for_robotics/21_smart_pointers.cpp), [`22_why_heap_and_smart_pointers.cpp`](cpp_for_robotics/22_why_heap_and_smart_pointers.cpp), [`23_weak_pointers.cpp`](cpp_for_robotics/23_weak_pointers.cpp), [`24_smartPointers_course.cpp`](cpp_for_robotics/24_smartPointers_course.cpp) | Stack/heap lifetime, `unique_ptr`, `shared_ptr`, moving ownership, reference counts, and non-owning `weak_ptr`. The supplemental note [`smart_pointer_goal_explained.md`](cpp_for_robotics/smart_pointer_goal_explained.md) and the code files add explanation/examples. |
| [`robot_data.txt`](cpp_for_robotics/robot_data.txt), [`voila.cpp`](cpp_for_robotics/voila.cpp) | `robot_data.txt` is the input/output file used by the file-I/O exercise; `voila.cpp` is an additional standalone exercise. |

Compile and run a single standalone exercise from the repository root with a
C++ compiler, for example:

```bash
g++ -std=c++17 cpp_for_robotics/01_hello.cpp -o /tmp/robotics_hello
/tmp/robotics_hello
```

Thread examples need thread support at compile time, for example:

```bash
g++ -std=c++17 -pthread \
  cpp_for_robotics/Multithreading_in_CPP/03_join_and_detach.cpp \
  -o /tmp/robotics_threads
```

### OOP and concurrency subprojects

- [`OOPS_in_Cpp/`](cpp_for_robotics/OOPS_in_Cpp/) revisits constructors,
  encapsulation, inheritance, abstraction, polymorphism, static members, and a
  LiDAR scanner example. [`principles.cpp`](cpp_for_robotics/OOPS_in_Cpp/principles.cpp)
  is the high-level OOP example; [`assignment.cpp`](cpp_for_robotics/OOPS_in_Cpp/assignment.cpp),
  [`constructors.cpp`](cpp_for_robotics/OOPS_in_Cpp/constructors.cpp),
  [`lidarScanner.cpp`](cpp_for_robotics/OOPS_in_Cpp/lidarScanner.cpp),
  [`staticMembers.cpp`](cpp_for_robotics/OOPS_in_Cpp/staticMembers.cpp), and
  [`ultimate.cpp`](cpp_for_robotics/OOPS_in_Cpp/ultimate.cpp) are practice/examples.
  [`java_vs_cpp_transcript.md`](cpp_for_robotics/OOPS_in_Cpp/java_vs_cpp_transcript.md)
  is supplemental material.
- [`Multithreading_in_CPP/`](cpp_for_robotics/Multithreading_in_CPP/) covers
  creating threads from functions/lambdas/functors/member functions, then
  joining/detaching and comparing sequential with threaded work. `join()` keeps
  the parent alive until the worker finishes; detaching does not wait and
  requires careful lifetime management. [`01_intro.cpp`](cpp_for_robotics/Multithreading_in_CPP/01_intro.cpp),
  [`02_types_to_create_thread.cpp`](cpp_for_robotics/Multithreading_in_CPP/02_types_to_create_thread.cpp),
  and [`03_join_and_detach.cpp`](cpp_for_robotics/Multithreading_in_CPP/03_join_and_detach.cpp)
  are source examples. [`03_join_and_detach`](cpp_for_robotics/Multithreading_in_CPP/03_join_and_detach)
  is an extensionless compiled ELF executable, not another source file.

**Connection to ROS:** ROS C++ callbacks are ordinary C++ methods/functions
invoked by an executor. Shared pointers appear throughout `rclcpp` APIs, and
`std::bind`/lambdas are often used to connect a callback to a subscription,
timer, or service.

## 6. Project B — ROS 2 crash course: C++ and Python pub/sub

[`ros2_crash_course_ws/src/`](ros2_crash_course_ws/src/) has two small
packages:

| Package/file | Role |
|---|---|
| [`cpp_pkg/src/cpp_pub.cpp`](ros2_crash_course_ws/src/cpp_pkg/src/cpp_pub.cpp) | `MinimalPublisher` publishes numbered text on `scribble` every 100 ms. |
| [`cpp_pkg/src/cpp_sub.cpp`](ros2_crash_course_ws/src/cpp_pkg/src/cpp_sub.cpp) | `MinimalSubscriber` subscribes to `scribble` and logs each message. |
| [`cpp_pkg/CMakeLists.txt`](ros2_crash_course_ws/src/cpp_pkg/CMakeLists.txt) | Finds dependencies, defines `cpp_pub`/`cpp_sub`, links ROS dependencies, and installs the executables. |
| [`cpp_pkg/package.xml`](ros2_crash_course_ws/src/cpp_pkg/package.xml) | Declares the C++ package and dependencies. |
| [`python_pkg/python_pkg/python_pub.py`](ros2_crash_course_ws/src/python_pkg/python_pkg/python_pub.py) | Python publisher on `scribble` using `std_msgs/msg/String`, at 1 Hz. |
| [`python_pkg/python_pkg/python_sub.py`](ros2_crash_course_ws/src/python_pkg/python_pkg/python_sub.py) | Python subscriber for `scribble` using `std_msgs/msg/String`. |
| [`python_pkg/setup.py`](ros2_crash_course_ws/src/python_pkg/setup.py) | Installs the package and registers `python_pub`/`python_sub` console commands. |
| [`python_pkg/setup.cfg`](ros2_crash_course_ws/src/python_pkg/setup.cfg), [`python_pkg/package.xml`](ros2_crash_course_ws/src/python_pkg/package.xml) | Python executable install location and package/dependency metadata. |
| `python_pkg/resource/python_pkg`, `python_pkg/python_pkg/__init__.py` | Ament package-index marker and Python package marker. |
| `python_pkg/test/` | Standard ament copyright, flake8, and docstring lint tests. |

**Important interoperability detail:** the C++ pair uses
`example_interfaces/msg/String`, while the Python pair uses
`std_msgs/msg/String`. Those are different ROS types, even though both contain
a string field and all four endpoints use the topic name `scribble`. The C++
publisher and Python subscriber (or the reverse) therefore do **not** form a
compatible connection as currently written. Keep the two same-language pairs
together, or deliberately change both sides to use the same message type.

This is a good place to practice `ros2 topic list -t`, `ros2 topic info`, and
`rqt_graph`: a matching name by itself does not mean compatible endpoints.

## 7. Project C — main workspace tutorial nodes

The central ROS examples are grouped into three code packages and one bringup
package:

```text
my_robot_bringup
  starts/configures nodes from my_cpp_pkg and my_python_pkg
my_cpp_pkg / my_python_pkg
  nodes and client/server examples in two languages
my_robot_interfaces
  custom messages/services used by both node packages
```

### `my_cpp_pkg`

[`my_cpp_pkg/src/`](ros2_ws/src/my_cpp_pkg/src/) contains:

| File | Node/lesson |
|---|---|
| [`first_cpp_node.cpp`](ros2_ws/src/my_cpp_pkg/src/first_cpp_node.cpp) | Minimal `rclcpp::Node`; timer callback increments `log_count` and logs periodically. Demonstrates node class, `this`, `std::bind`, timer lifetime, and `spin`. |
| [`robot_news_station.cpp`](ros2_ws/src/my_cpp_pkg/src/robot_news_station.cpp) | Reads `robot_name`, publishes `example_interfaces/msg/String` on `robot_news` from a timer. |
| [`smartphone.cpp`](ros2_ws/src/my_cpp_pkg/src/smartphone.cpp) | Subscribes to `robot_news` and logs received text. |
| [`number_publisher.cpp`](ros2_ws/src/my_cpp_pkg/src/number_publisher.cpp) | Publishes `Int64` on `number` using a timer; declares `count` and `timer_period` parameters. |
| [`number_counter.cpp`](ros2_ws/src/my_cpp_pkg/src/number_counter.cpp) | Subscribes to `number`, increments `number_count_`, publishes it on `number_count`, and serves `reset_counter` (`example_interfaces/srv/SetBool`). |
| [`add_two_ints_server.cpp`](ros2_ws/src/my_cpp_pkg/src/add_two_ints_server.cpp) | Adds request fields `a` and `b`, responds with `sum`. |
| [`add_two_ints_client.cpp`](ros2_ws/src/my_cpp_pkg/src/add_two_ints_client.cpp) | Class-based asynchronous `AddTwoInts` client; callback receives the future. |
| [`add_two_ints_client_no_oop.cpp`](ros2_ws/src/my_cpp_pkg/src/add_two_ints_client_no_oop.cpp) | Procedural-style client using `spin_until_future_complete`. |
| [`hardware_status_publisher.cpp`](ros2_ws/src/my_cpp_pkg/src/hardware_status_publisher.cpp) | Publishes custom `HardwareStatus` every second. |
| [`battery.cpp`](ros2_ws/src/my_cpp_pkg/src/battery.cpp) | Timer-based battery simulation; asynchronously calls custom `SetLed` to change LED state. |
| [`led_panel.cpp`](ros2_ws/src/my_cpp_pkg/src/led_panel.cpp) | `set_led` service server and periodic/current-state publisher for `LedPanelState`. |
| [`led_panel_node.cpp`](ros2_ws/src/my_cpp_pkg/src/led_panel_node.cpp) | Present but empty; the built LED server executable is `led_panel_server`, from `led_panel.cpp`. |

[`my_cpp_pkg/CMakeLists.txt`](ros2_ws/src/my_cpp_pkg/CMakeLists.txt) is the
source of truth for executable targets, dependencies, and installation. Adding
a `.cpp` file alone does not make it runnable: it must be an executable target,
have its ament dependencies, and be installed. [`package.xml`](ros2_ws/src/my_cpp_pkg/package.xml)
declares runtime/build dependencies such as `rclcpp`, `example_interfaces`,
and `my_robot_interfaces`.

### `my_python_pkg`

[`my_python_pkg/my_python_pkg/`](ros2_ws/src/my_python_pkg/my_python_pkg/)
contains Python counterparts for the basic node, news publisher/subscriber,
number publisher/counter, `AddTwoInts` client/server, and hardware-status
publisher. The class-and-function roles mirror the C++ examples:

- [`first_python_node.py`](ros2_ws/src/my_python_pkg/my_python_pkg/first_python_node.py):
  timer and logger on a minimal `rclpy` node.
- [`robot_news_station.py`](ros2_ws/src/my_python_pkg/my_python_pkg/robot_news_station.py)
  / [`smartphone.py`](ros2_ws/src/my_python_pkg/my_python_pkg/smartphone.py):
  `robot_news` publisher/subscriber.
- [`number_publisher.py`](ros2_ws/src/my_python_pkg/my_python_pkg/number_publisher.py)
  / [`number_counter.py`](ros2_ws/src/my_python_pkg/my_python_pkg/number_counter.py):
  `number` to `number_count` pipeline.
- [`add_two_ints_server.py`](ros2_ws/src/my_python_pkg/my_python_pkg/add_two_ints_server.py)
  / [`add_two_ints_client.py`](ros2_ws/src/my_python_pkg/my_python_pkg/add_two_ints_client.py):
  service callback and asynchronous future callback.
- [`add_two_ints_client_no_oop.py`](ros2_ws/src/my_python_pkg/my_python_pkg/add_two_ints_client_no_oop.py):
  procedural client comparison.
- [`hardware_status_publisher.py`](ros2_ws/src/my_python_pkg/my_python_pkg/hardware_status_publisher.py):
  publishes the custom hardware status type.
- [`first_python_node_explained.md`](ros2_ws/src/my_python_pkg/my_python_pkg/first_python_node_explained.md):
  longer notes on the minimal Python node.

[`setup.py`](ros2_ws/src/my_python_pkg/setup.py) maps Python modules to
executable names through `console_scripts`; [`setup.cfg`](ros2_ws/src/my_python_pkg/setup.cfg)
places those scripts where `ros2 run` expects them. `package.xml` declares
dependencies and lint test dependencies. `resource/my_python_pkg` and
`__init__.py` are package/install markers; `test/` contains the standard
copyright, flake8, and pep257 checks.

### `my_robot_interfaces`

This is the shared custom-interface package, consumed by both C++ and Python
nodes. Its `.msg` and `.srv` files are compiled/generated through
[`CMakeLists.txt`](ros2_ws/src/my_robot_interfaces/CMakeLists.txt), and
[`package.xml`](ros2_ws/src/my_robot_interfaces/package.xml) marks it as an
interface package.

| Interface | Fields/meaning | Used by |
|---|---|---|
| [`msg/HardwareStatus.msg`](ros2_ws/src/my_robot_interfaces/msg/HardwareStatus.msg) | `temperature`, `motor_status`, `debug_message` | Hardware status publishers. |
| [`msg/LedPanelState.msg`](ros2_ws/src/my_robot_interfaces/msg/LedPanelState.msg) | `int32[] led_panel_state` (variable-length sequence) | LED panel state topic. |
| [`srv/SetLed.srv`](ros2_ws/src/my_robot_interfaces/srv/SetLed.srv) | Request: `led_number`, `state`; response: `success` | Battery client and LED panel server. |
| [`srv/ComputeRectangleArea.srv`](ros2_ws/src/my_robot_interfaces/srv/ComputeRectangleArea.srv) | Request: `length`, `breadth`; response: `area` | Interface-definition exercise; no corresponding node implementation is listed in this workspace. |

To add/change a custom interface, edit the `.msg`/`.srv`, list it in
`rosidl_generate_interfaces`, keep the interface package metadata correct,
rebuild that package, then rebuild dependent packages and source the workspace.

### `my_robot_bringup`

This package installs launch files and YAML configuration. It connects the
publisher/counter, robot-news, and parameter examples:

- [`launch/number_app.launch.py`](ros2_ws/src/my_robot_bringup/launch/number_app.launch.py)
  starts a Python publisher and C++ counter, renames their node names, and
  remaps `number` to `renamed_number`.
- [`launch/number_app.launch.xml`](ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml)
  demonstrates XML launch, namespace `/abcdNS`, remappings, and YAML parameter
  loading. It also remaps the counter output to `renamed_number_count`.
- [`launch/number_app_from_python.launch.xml`](ros2_ws/src/my_robot_bringup/launch/number_app_from_python.launch.xml)
  shows an XML launch file including the Python launch file.
- [`launch/robot_news_station_app.launch.xml`](ros2_ws/src/my_robot_bringup/launch/robot_news_station_app.launch.xml)
  launches multiple named news-station instances plus a smartphone subscriber.
- [`config/number_params.yaml`](ros2_ws/src/my_robot_bringup/config/number_params.yaml)
  supplies `count` and `timer_period` values.
- [`config/robo_news_params.yaml`](ros2_ws/src/my_robot_bringup/config/robo_news_params.yaml)
  assigns each named publisher a `robot_name`.
- [`CMakeLists.txt`](ros2_ws/src/my_robot_bringup/CMakeLists.txt) installs
  `launch/` and `config/`; [`package.xml`](ros2_ws/src/my_robot_bringup/package.xml)
  declares the runtime node-package dependencies.

**Parameter-file check:** the XML number launch places the publisher in
`/abcdNS` but the YAML selector is `/renamed_number_publisher`. Parameter-file
selectors are normally matched against a node's fully qualified name, so verify
the effective values with `ros2 param get` when using this launch rather than
assuming the YAML entry applied. The Python number publisher handles
`count`/`timer_period` updates by updating its state/recreating its timer. The
C++ publisher's parameter callback currently checks for a parameter named
`number`, while its declared parameters are `count` and `timer_period`; do not
assume live updates work identically in both implementations.

### Runtime flow: numbers and news

```text
number_publisher --(Int64: number)--> number_counter
number_counter   --(Int64: number_count)--> echo/recorder
client           --(SetBool: reset_counter)--> number_counter

robot_news_station --(String: robot_news)--> smartphone
```

The full topic name can change with namespace/remapping. Inspect the live graph
and topic list after launching; do not infer final names only from the strings
inside `create_publisher`.

### LED and hardware-status examples: read carefully

The intended LED flow is `Battery` client → `set_led` service → `LedPanel`
state → `led_panel_state` topic. There are two implementation details worth
remembering before treating this as a working hardware model:

1. `LedPanelState.msg` declares a variable-length array. `led_panel.cpp` writes
   into array indices without first resizing the message's array; check/size
   that sequence before indexing it.
2. The LED server initializes three states (valid indices `0..2`), while
   `battery.cpp` requests LED index `3`. The server's bounds check rejects that
   request. Align the configured panel size and requested index before relying
   on the battery/LED demo.

These are notes about the code as currently written, not changes made by this
guide.

## 8. Project D — TurtleSim “catch them all”

This is a multi-package application:

```text
turtlegame_interfaces
        ↑
turtlesim_catch_them_all
        ↑
turtlegame_bringup  +  turtlesim
```

### Interfaces

- [`Turtle.msg`](ros2_ws/src/turtlegame_interfaces/msg/Turtle.msg) stores one
  target's `name`, `x`, and `y`.
- [`TurtleArray.msg`](ros2_ws/src/turtlegame_interfaces/msg/TurtleArray.msg)
  stores `Turtle[] turtles`, an array/sequence of those custom messages.
- [`CatchTurtle.srv`](ros2_ws/src/turtlegame_interfaces/srv/CatchTurtle.srv)
  requests a turtle `name` and responds with `success`.
- [`CMakeLists.txt`](ros2_ws/src/turtlegame_interfaces/CMakeLists.txt) generates
  the interfaces; [`package.xml`](ros2_ws/src/turtlegame_interfaces/package.xml)
  records the interface and turtlesim dependencies.

### Nodes and data flow

- [`turtle_spawner.cpp`](ros2_ws/src/turtlesim_catch_them_all/src/turtle_spawner.cpp)
  periodically calls the built-in turtlesim `spawn` service with random
  coordinates, saves the returned name and generated position in a
  `TurtleArray`, and publishes `alive_turtles`. It also provides the custom
  `catch_turtle` service; when a name is found it removes it from the list and
  asks turtlesim's `kill` service to remove the turtle.
- [`turtle_controller.cpp`](ros2_ws/src/turtlesim_catch_them_all/src/turtle_controller.cpp)
  subscribes to `turtle1/pose` and `alive_turtles`, periodically selects the
  nearest target, calculates its distance and heading, and publishes
  `geometry_msgs/msg/Twist` to `turtle1/cmd_vel`. When within its threshold it
  requests `catch_turtle`.
- [`turtlesim_catch_them_all/CMakeLists.txt`](ros2_ws/src/turtlesim_catch_them_all/CMakeLists.txt)
  builds/installs both executables and declares their dependencies.
- [`turtlesim_catch_them_all/package.xml`](ros2_ws/src/turtlesim_catch_them_all/package.xml)
  declares the package dependencies.
- [`turtlegame_bringup/launch/turtlegame.launch.xml`](ros2_ws/src/turtlegame_bringup/launch/turtlegame.launch.xml)
  starts controller, spawner, and `turtlesim_node`, loading the turtle
  background parameters.
- [`turtlegame_bringup/config/turtle_params.yaml`](ros2_ws/src/turtlegame_bringup/config/turtle_params.yaml)
  configures the turtlesim background RGB values.
- [`turtlegame_bringup/CMakeLists.txt`](ros2_ws/src/turtlegame_bringup/CMakeLists.txt)
  installs launch/config files; its `package.xml` declares runtime
  dependencies.

```text
turtle1/pose ───────────────> turtle_controller
alive_turtles ──────────────> turtle_controller
turtle_controller ──cmd_vel─> turtlesim_node
turtle_spawner ──spawn──────> turtlesim_node
turtle_spawner ──kill───────> turtlesim_node
turtle_spawner ──alive_turtles──> turtle_controller
turtle_controller ──catch_turtle──> turtle_spawner
```

The controller's `DISTANCE_GAIN` and `ANGLE_GAIN` scale the velocity command.
It normalizes angular difference to `[-π, π]` to avoid turning the long way
around the wrap boundary. This project is a useful bridge from topics and
services to feedback control, trigonometry, and custom interface composition.

**As-written behavior to keep in mind:** the spawner's timer interval is 900 ms
(despite a nearby comment saying 1.5 s). The catch service sends the turtlesim
kill request asynchronously and reports success when the request is submitted,
not after confirming the kill response; the controller also checks/calls catch
on a periodic timer. These details matter when debugging edge cases.

## 9. Project E — Red Cherry Bot description and Gazebo simulation

This work is split between a robot-description package and a simulation bringup
package:

```text
red_cherrybot_description: Xacro + RViz/display launch
red_cherrybot_bringup: world + model resources + bridge config + Gazebo launch
```

### Robot description: `red_cherrybot_description`

- [`urdf/model.urdf.xacro`](ros2_ws/src/red_cherrybot_description/urdf/model.urdf.xacro)
  is the Xacro entry point; it includes common properties, mobile base, camera,
  arm, and Gazebo plugin fragments.
- [`urdf/common_properties.xacro`](ros2_ws/src/red_cherrybot_description/urdf/common_properties.xacro)
  defines shared materials and inertia macros for boxes, cylinders, and spheres.
- [`urdf/mobile_base.xacro`](ros2_ws/src/red_cherrybot_description/urdf/mobile_base.xacro)
  defines the base, two continuous-drive wheels, caster, footprint, geometry,
  masses/inertia, and their fixed/continuous joints. Dimensions are Xacro
  properties such as `base_length`, `base_width`, and `wheel_radius`.
- [`urdf/mobile_base_gazebo.xacro`](ros2_ws/src/red_cherrybot_description/urdf/mobile_base_gazebo.xacro)
  configures caster friction and Gazebo's differential-drive and joint-state
  plugins. The diff-drive plugin relates the two wheel joints to `odom` and the
  base-footprint frame.
- [`urdf/arm.xacro`](ros2_ws/src/red_cherrybot_description/urdf/arm.xacro)
  defines the arm base, forearm, elbow, and fixed/revolute joints with limits,
  axes, damping, and inertia.
- [`urdf/arm_gazebo.xacro`](ros2_ws/src/red_cherrybot_description/urdf/arm_gazebo.xacro)
  adds joint-position controller and joint-state publisher plugins for the two
  revolute joints.
- [`urdf/camera.xacro`](ros2_ws/src/red_cherrybot_description/urdf/camera.xacro)
  defines the camera link, optical frame transform, camera sensor properties,
  and Gazebo image/camera-info topics.
- [`launch/display.launch.py`](ros2_ws/src/red_cherrybot_description/launch/display.launch.py)
  expands Xacro into `robot_description`, starts `robot_state_publisher`,
  joint-state GUI, and RViz2 with the saved config.
- [`rviz/urdf_config.rviz`](ros2_ws/src/red_cherrybot_description/rviz/urdf_config.rviz)
  stores the RViz view/display configuration.
- [`CMakeLists.txt`](ros2_ws/src/red_cherrybot_description/CMakeLists.txt)
  installs the URDF, launch, and RViz resources; `package.xml` identifies the
  ament package.

**URDF mental model:** links are rigid bodies; joints connect links into a
kinematic tree. `visual` is for rendering, `collision` for contact checking,
and `inertial` (mass, center of mass, inertia tensor) for physical simulation.
Joint origins and axes define transforms and motion. Xacro adds reusable
properties/macros/includes and expands to regular URDF. `robot_state_publisher`
uses the robot description and joint states to publish TF; RViz displays the
result. The TF tree is not the same visualization as the node/topic graph in
`rqt_graph`.

### World and runtime: `red_cherrybot_bringup`

- [`worlds/depot_warehouse.world`](ros2_ws/src/red_cherrybot_bringup/worlds/depot_warehouse.world)
  defines the `default` world, physics/user-command/scene/sensor systems,
  directional light, ground plane, and `model://Depot` inclusion.
- [`models/Depot/model.config`](ros2_ws/src/red_cherrybot_bringup/models/Depot/model.config)
  identifies the model entry point. `model.sdf`, `meshes/`, materials,
  textures, and thumbnails form one intact Gazebo model asset directory; keep
  relative resource paths and folder names together.
- [`config/gazebo_bridge.yaml`](ros2_ws/src/red_cherrybot_bringup/config/gazebo_bridge.yaml)
  maps selected Gazebo topics to ROS 2 and vice versa: clock, joint states, TF,
  velocity command, camera image/info, and arm position commands.
- [`launch/red_cherrybot_gazebo.launch.xml`](ros2_ws/src/red_cherrybot_bringup/launch/red_cherrybot_gazebo.launch.xml)
  expands the Xacro description, starts `robot_state_publisher` and RViz,
  sets `GZ_SIM_RESOURCE_PATH`, starts Gazebo with the Depot world, spawns the
  robot from `robot_description`, and launches `ros_gz_bridge`.
- [`sensor_integration_tutorial.md`](ros2_ws/src/red_cherrybot_bringup/sensor_integration_tutorial.md)
  explains why the Gazebo Sensors system plugin belongs under the world and
  why physical `<sensor>` declarations belong to a model/link.
- [`CMakeLists.txt`](ros2_ws/src/red_cherrybot_bringup/CMakeLists.txt) installs
  launch/config/models/worlds and the sensor tutorial; `package.xml` lists
  simulation runtime dependencies.

Gazebo's `model://Depot` is a resource lookup, not an arbitrary filesystem
path. `GZ_SIM_RESOURCE_PATH` must include the installed `models` directory.
Likewise, the bridge's Gazebo topic path includes the world name: this world is
`default`, so a bridge entry referring to an older `/world/empty/...` path
would not match.

Typical launch and verification:

```bash
cd ~/Desktop/robotics/ros2_ws
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch red_cherrybot_bringup red_cherrybot_gazebo.launch.xml

# In another sourced terminal
ros2 topic list -t
ros2 topic echo /joint_states
gz topic -l
```

The installed package share is used at runtime. If a newly added world/model
asset does not appear, rebuild the bringup package and source the workspace;
then verify the resource path and exact Gazebo topic name. The longer
[`world_setup_guide.md`](world_setup_guide.md) explains the original
resource-path/world-name failure mode.

## 10. Project F — bags and supplemental notes

The bag folders are self-contained recorded datasets:

- [`bags/number_count_rosbag/`](bags/number_count_rosbag/) contains an MCAP
  recording of `/number_count` (`example_interfaces/msg/Int64`).
- [`bags/both_tops/`](bags/both_tops/) contains `/number` and `/number_count`
  recordings, both `example_interfaces/msg/Int64`.
- [`bags/rosbag2_2026_06_04-11_18_43/`](bags/rosbag2_2026_06_04-11_18_43/)
  is another timestamped MCAP recording; inspect its `metadata.yaml` with
  `ros2 bag info` to see its topics and duration.

Supplemental material:

- [`Section4/services.md`](Section4/services.md): request/response semantics,
  service naming/types, and why the examples use standard `AddTwoInts` before
  introducing custom `.srv` files.
- [`Mechanics/actuators.md`](Mechanics/actuators.md): actuator types and
  selection factors such as torque, speed, precision, power, duty cycle, and
  control method.
- [`Mechanics/moment_shortcut.md`](Mechanics/moment_shortcut.md): moment
  direction/sign convention and Varignon's theorem.
- [`Mechanics/mechatronics_plan_HTML.html`](Mechanics/mechatronics_plan_HTML.html)
  with its sibling CSS directory: a separate mechatronics planning page.

## 11. Quick recall: what to inspect when something does not work

| Symptom | First checks |
|---|---|
| `ros2 run` cannot find a package/executable | Correct workspace sourced? Built from the correct workspace root? Is the executable registered and installed? Check `ros2 pkg executables <package>`. |
| Topic exists but subscriber sees nothing | Exact resolved topic name/remaps/namespace? Same message type? Compatible QoS? Is the publisher currently running? |
| Node cannot find a service | Check `ros2 service list -t`, server node state, exact service name/type, then wait/client logic. |
| Parameter seems ignored | Check node FQN with `ros2 node list`; check YAML selector and namespace; inspect with `ros2 param get`. |
| Custom interface import/build fails | Build interface package first or use `--packages-up-to`; check `.msg`/`.srv` is listed in CMake; rebuild and re-source. |
| Launch works in source but not after install | Ensure launch/config/world/model folders are installed by CMake and rebuild the package. |
| Gazebo world/model cannot load | Check `GZ_SIM_RESOURCE_PATH`, installed model folder, `model://` casing, and intact mesh/texture paths. |
| Gazebo bridge topic has no data | Compare the exact world/model topic path and ROS/Gazebo message types/direction in bridge YAML. |
| `rqt_graph` appears empty | Start the nodes first, check ROS environment/domain, and clear graph filters. Remember it only shows the live ROS graph. |

## 12. Suggested small revision exercises

Do one at a time; each can be completed in a short session:

1. Build the crash-course workspace and draw the two same-type pub/sub paths.
   Then explain why matching topic names are not enough for the mixed
   C++/Python type pair.
2. Run the number app, use `rqt_graph`, echo `number_count`, and locate the
   service and parameters with the CLI.
3. Open `HardwareStatus.msg` and explain how a field in the interface becomes
   a generated C++/Python field.
4. Trace `set_led` from client request through service callback to state topic;
   identify the two LED array/index issues described above.
5. Run TurtleSim and trace one target from spawn response → `alive_turtles` →
   nearest-target calculation → `cmd_vel` → catch request.
6. Expand `model.urdf.xacro`, identify the parent/child links of each joint, and
   compare the TF tree in RViz with the node graph in `rqt_graph`.
7. Inspect one bag's metadata, replay it, and compare the replayed topics with
   the original live nodes.

The goal is not to memorize every line. Be able to explain each package's
responsibility, follow one message/request end-to-end, and know which command
or file confirms your understanding.
