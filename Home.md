Welcome to the FExT2-Frontier-Exploration-for-Turtlebot wiki!

This page provides some theoretical and technical insights into the workings of this codebase.

There are two main nodes: frontier_exploration and move_to_pt. The communication between the two is based on ROS Actions. Actions are similar to services, but more relevant in cases where a node asks another node to move the robot and expects some intermediate feedback and a final result when the task is done. In our case, the get_goal() function is called in the init, which continuously iterates, sending an action when required and getting feedback and results.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/main_action.png" alt="testing" height="200">

## frontier_exploration

This node is responsible for processing the occupancy image and identifying frontiers. Essentially, it uses the FrontierDetector class in the frontier_classes.py file in the utils_lib folder. The get_goal() function first calls the setmapNpose() method of the FrontierDetector class, which updates the two respective attributes of the class. Then, the get_candidate_point() method of the class is called. This is the main function responsible for using the occupancy map and the pose to return the candidate points in occupancy map coordinates in an ordered manner according to the IG criterion specified.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/frontier_node.png" alt="testing" height="300">

This function achieves its purpose by calling three other methods. The input is an occupancy map as shown.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/frontier_1.png" alt="testing" height="300">

The identify_frontiers() method uses this map and performs selective edge detection. The end output is a binary image with background cells of value 0 and frontier cells of value 255. The 255 value is chosen to make image processing in the next function easier.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/frontier_2.png" alt="testing" height="300">

This binary image is used by the label_image() method. It is responsible for labeling or clustering the frontier cells based on connectivity. This is achieved using the scikit-image package.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/frontier_3.png" alt="testing" height="300">

The same package is also used to extract the centroids of each of the clustered frontiers. These serve as the candidate (possible goal) points.

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/report_images/frontier_4.png" alt="testing" height="300">

The select_point() method is responsible for creating a sorted list of points according to the IG criterion described. Different functions are created for different IG criteria. These include:
1. nearest_frontier
2. farthest_frontier
3. maximum_area
4. maximum_information_gain
5. biggest_cluster
6. dist_weighted_information_gain

Finally, after all this, the get_candidate_point() method of the FrontierDetector class returns the ordered list of candidate points to the get_goal function of the frontier_exploration node. Then the first point is selected and sent as a goal to the move_to_point node.

All other functions in this node are either visualizations or helper functions.

## move_to_pt

The move_to_pt node acts as an action server, which receives the goal point, and is responsible for motion planning and control of the robot. The main two design choices are the motion planner and controller. Currently, there are nine motion planner choices: RRTStarOMPL, InRRTStar-, FMT-, BIT-, InRRTStar-Dubins, FMT-Dubins, BIT-Dubins, InRRTStar-BSpline, FMT-BSpline, BIT-BSpline.

The motion planners that include Dubins or Spline need a curved controller. A sample of setting the two variables in the init of the node is shown below:

**self.planner_config = 'BIT-'**

**self.curved_controller = False**

The execute_action() function receives the goal from the frontier_exploration client node. It saves the goal and plans the path. It also returns the action call with feedback (distance to goal) and result (success when goal is reached).

get_gridmap() is the occupancy map callback. It stores the map and its info. It also checks if the path is valid; otherwise, it recomputes the path. Additionally, it also checks if the goal has become invalid, in which case, it sets reached as True, which prompts the frontier_exploration client node to provide a new point.

The plan() function calls compute_path(), with the specified planner_config and other planning-related parameters. The compute_path() function then computes the path by calling the appropriate planner and smoother according to the specified planner_config.

The controller() function is periodically called to actively steer the robot on the path. A straight-line or curved controller is chosen depending on the curved_controller attribute specified in init.

## Extras:
The save map node subscribes to the occupancy map and saves the (dilated?) map as a numpy array txt file.

## Visualizations

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/set4_vis/d1.png" alt="testing" height="400" width="400">

**Occupancy Grid**

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/set1_results/testing.png" alt="testing" height="400" width="400">

**Frontier Extraction**

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/set1_results/frontiers.png" alt="frontiers" height="400" width="400">

**Clustering**

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/set1_results/clustered.png" alt="clustered" height="400" width="400">

**Candidate Points Selection**

<img src="https://raw.githubusercontent.com/KhAlamdar11/FExT2-Frontier-Exploration-for-Turtlebot/master/media/set1_results/frontiercenter.png" alt="frontiercenter" height="400" width="400">
