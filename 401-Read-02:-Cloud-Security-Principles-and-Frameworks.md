# AWS Architecture - Compute Abstractions on AWS
## 1. Explain the levels of abstraction in AWS to someone without a technical background.



Amazon Web Services (AWS) is like a versatile toolbox that empowers you to build and manage digital creations, be it websites, applications, or data storage solutions. Now, let's explore the concept of levels of abstraction using a house-building analogy.

At the lowest level of abstraction, you're dealing with the fundamental building blocks. In the context of constructing a house, this would encompass the foundation, walls, plumbing, and electricity. These are the basic, yet crucial, elements that form the core of your project.

As you ascend to higher levels of abstraction, the focus shifts to more complex and comprehensive aspects. In our house analogy, this could be likened to designing the layout of the rooms, selecting wall colors, and choosing furniture. Similarly, in AWS, this level might involve utilizing databases to organize and manage your data efficiently. Here, you're orchestrating the individual components to create a cohesive whole.

The highest level of abstraction is where you step back and contemplate the big picture. In our house example, this translates to the overall design aesthetic and ensuring that every element works harmoniously to create a comfortable living environment. Within AWS, this level is exemplified by services such as Lambda. With Lambda, you can simply upload your code, and AWS takes care of executing it for you, abstracting away the underlying infrastructure management.

In summary, AWS offers a range of services catering to different levels of abstraction, providing you with the tools to build, manage, and scale your digital endeavors efficiently, allowing you to focus on the aspects that truly matter.


## 2. What are the control plane and data plane responsible for in container abstraction?

A control plane plays a pivotal role in container management by exposing APIs and interfaces that enable the definition, deployment, and lifecycle management of containers. It serves as the brain that orchestrates and controls the container ecosystem.

On the other hand, a data plane focuses on providing the necessary capacity and resources for containers to run and connect to a network. It ensures that containers have the required infrastructure to execute their tasks effectively.

## 3. Where does AWS Lambda fall in the layers of abstraction and what makes it so special?

Within the AWS ecosystem, Lambda occupies a distinctive position in the "function" layer of abstraction. What sets Lambda apart is its ability to liberate users from the burden of managing and operating a comprehensive OS instance to execute their code. Instead, Lambda offers a streamlined approach where users can simply upload their code, and AWS takes care of the intricate task of scaling and executing it. This unique characteristic of Lambda empowers developers to focus on their code rather than the underlying infrastructure.