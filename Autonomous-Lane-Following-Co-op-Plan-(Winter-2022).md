### Week 1

- Deep learning overview and crash course
- Install deep learning tools on computer (Python, Keras, Tensorflow etc.)
- Train a CNN on the CIFAR-10 and CIFAR-100 datasets (follow this tutorial: https://machinelearningmastery.com/how-to-develop-a-cnn-from-scratch-for-cifar-10-photo-classification/)
- The last co-ops put some documentation here: https://github.com/RVSagar/uw-auto-rc-car/tree/deepLearning_neha . There are some helpful links and tutorials here to get started especially for installing the deep learning tools.

### Week 2

- Continue on CIFAR-10 and CIFAR-100 dataset training
- Set up ROS and Autonomous RC Car simulator (instructions here: https://github.com/RVSagar/uw-auto-rc-car)
    - If your main OS is Windows, you'll need to use a virtual machine to install Ubuntu or dual boot your computer with Ubuntu
    - The simulator is based on ROS/Gazebo and Docker, read up on these technologies for a quick understanding
    - Test basic car controls to ensure simulator is setup correctly

### Week 3

- Continue on Week 2 deliverables
- Present some learnings from the Deep Learning tutorial in our weekly meeting (update your issues with an informal summary)
- Get Ubuntu installed on a VM or Dual-Boot. Get Docker + RC car simulator working
    - The most performant option will be to dual-boot Ubuntu on your computers but if that's not an option you'd like to take on, you could run a VM. See here: https://www.vmware.com/ca/products/workstation-player/workstation-player-evaluation.html, https://releases.ubuntu.com/20.04/
    - A nice VMWare Workstation Player install guide: https://dellwindowsreinstallationguide.com/vmware-ubuntu-20-04/

## Week 4

- Fix Ubuntu installs. Get Docker + RC car simulator working
- We'll start looking a bit into some lane-following algorithms now
    - Read through this paper from NVIDIA, outlining a basic lane-following approach: https://images.nvidia.com/content/tegra/automotive/images/2016/solutions/pdf/end-to-end-dl-using-px.pdf
- ROS Tutorial
    - I think I've found something decent: https://www.theconstructsim.com/robotigniteacademy_learnros/ros-courses-library/ros-python-course/
        - Make an account on The Construct and start with this course. It's nice because they have a fully-featured ROS web environment that you can learn from. The associated videos for this course are here: https://www.youtube.com/watch?v=DBFYZRMLr70&list=RDCMUCt6Lag-vv25fTX3e11mVY1Q&index=1
        - Note: you get 8 hours a day available in the web environment to do programming/etc. using the free tier account.
- Free one that is based on the ROS Wiki: https://www.youtube.com/watch?v=9U6GDonGFHw&list=PLJNGprAk4DF5PY0kB866fEZfz6zMLJTF8

## Week 5
- Finish off any week 4 tasks
    - Get Docker + RC car simulator working
- Finish reading the NVIDIA paper
- Finish off ROS tutorial from Udemy. This term we're using this: https://www.udemy.com/course/ros-basics-1/
- Sagar to be in touch later in the week (Maybe Thursday) to see whether we can squeeze in an hour to explain the RC car simulator. If no time this week, move to the following Monday (Week 6)

## Week 6
- Finish off ROS Udemy course
- Review RC car development objectives with Sagar
- Read NVIDIA paper
- Start using road_dataset_generation package to generate some road images for training
- Make a branch of the master for your deep learning development
    - Explore simple_lane_drive.py and come back with any questions (this is to learn the Car API, interfacing with sensors etc.)
    - Review road_dataset_generation and generate a set of images (generate_dataset.py). Start with a small number of images so you don't fill up your hardrive (e.g. 100).

## Week 7
- Read NVIDIA Paper (we'll definitely discuss it this week)
- Continue on the road_dataset_generation package and generate some road images
- Train a network using the road images (Setup the basic code structure in Python even if the Network isn't great yet)

## Week 8
- Continue trying new strategies to improve network accuracy on road dataset images

## Week 9
- Fix Docker images + development strategy (Liam move to Windows for training, Tily Ubuntu VM + Docker with Tensorflow CPU)

## Week 10
- Continue Deep Learning Training on Lane Following

## Week 11

## Week 12

## Week 13
- Try running deep learning lane following models on the Gazebo simulator
- Improve training accuracy of model