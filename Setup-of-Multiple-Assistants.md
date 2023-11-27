Introducing Multiple Assistants on the Same Device with "LetMeDoIt AI"

We are excited to announce a new feature of "LetMeDoIt AI" that allows users to install multiple assistants on the same device. With this feature, you now have the option to choose from four different Python packages: "letmedoit", "myhand", "cybertask", and "taskwiz". Each package represents a unique assistant with its own memory store and setup, providing you with a personalized and tailored experience for different purposes.

Advantages of Having Multiple Assistants:

1. Personalization: By having multiple assistants, you can customize each assistant to serve specific purposes or tasks. For example, you can have one
assistant dedicated to work-related tasks, another for personal tasks, and so on. This level of personalization allows you to streamline your interactions and efficiently manage different aspects of your life.

2. Enhanced Efficiency: With multiple assistants, you can divide tasks among them, enabling parallel execution of tasks. This means you can simultaneously work on different projects or handle various requests without any overlap or confusion. It saves you time and boosts your productivity.

3. Specialization: Each assistant can be designed to excel in specific areas or domains. For instance, one assistant might be specialized in data analysis, another in natural language processing, and another in image recognition. By leveraging the strengths of different assistants, you can access the expertise you need for different tasks, ensuring accurate and efficient results.

4. Memory Separation: Each assistant has its own memory store, which means they can retain information independently. This separation allows you to maintain separate contexts and data for different tasks or projects. It prevents cross-contamination of information and ensures that each assistant operates within its designated scope.

How to Get Started:

To take advantage of this feature, simply install the desired assistant packages from PyPI (Python Package Index). Once installed, you can import and use each assistant in your Python scripts or interactive sessions. Each assistant comes with its own set of functionalities and capabilities, providing you with a diverse range of options to meet your specific needs.

We believe that having multiple assistants on the same device empowers you to achieve more, stay organized, and efficiently manage your tasks. Experience the power of "LetMeDoIt AI" with the flexibility and personalization of multiple assistants today!

# Installation

# Having Multiple LetMeDoIt Assistants of Different Names

![different_memore_stores](https://github.com/eliranwong/letmedoit/assets/25262722/fba1a351-18f6-4f13-9f43-b954fff081b2)

What is the purpose of having multiple assistants with different names installed
 on the same device?

1. Specialization: Each assistant can be designed and trained to excel in 
specific tasks or domains. For example, LetMeDoIt can be specialized in executing 
commands and performing system-level tasks, while MyHand Bot can be specialized 
in natural language processing and conversation-based tasks. This specialization
allows each assistant to handle its designated tasks more efficiently and 
effectively.

2. Memory and Context: Each assistant retains its own memory and context, which 
means they can remember past conversations, tasks, and information specific to 
their assigned name. This allows for a more personalized and tailored experience
when interacting with each assistant.

3. Multitasking: With multiple assistants installed, you can assign different 
tasks to different assistants simultaneously. This enables you to perform 
multiple tasks at once without overburdening a single assistant. For example, 
you can ask LetMeDoIt to execute a code snippet while simultaneously asking MyHand
Bot to search for information on the internet.

4. Scalability: Installing multiple assistants provides scalability options. You
can add or remove assistants based on your needs and the complexity of the tasks
you want to accomplish. This flexibility allows you to adapt to changing 
requirements and ensure optimal performance.

5. Redundancy and Backup: Having multiple assistants provides redundancy and 
backup options. If one assistant encounters an issue or becomes unavailable, you
can rely on the other assistants to continue performing tasks and providing 
assistance. This helps to minimize downtime and ensures continuity of service.

Overall, having multiple assistants with different names installed on the same 
device allows for specialization, improved memory and context, multitasking, 
scalability, and redundancy. It enhances the capabilities of your device and 
provides a more comprehensive and efficient assistant experience.

# Ideas

* You may enable or disable different plugins in different assistants.  It helps to improve efficiency and save token cost. 

* You may enable enhanced command execution in one assistant to focus on code execution with it and disable this feature in another assistant to work on with function callings automatically.

* Use one assistant for storing memory about work and another one for a different purpose.

# Suggestion on Setup of Multiple Assistants

We recommend setting up a virtual environment for each assistant. Since the Let
MeDoIt AI assistants are capable of installing packages, it is better to run 
each assistant in a separate environment.

> cd ~

> mkdir apps

> cd apps

> python3 -m venv myhand

> python3 -m venv letmedoit

> source myhand/bin/activate

> pip install --upgrade myhand

> myhand

> deactivate

> source letmedoit/bin/activate

> pip install --upgrade letmedoit

> letmedoit

> deactivate

Remarks: Desktop shortcuts are created on when assistants are first launched.

## To add more, e.g. add one more to name it "Eliran Wong", haha! 

> python3 -m venv eliran

> source eliran/bin/activate

> pip install letmedoit

> letmedoit

1. Enter a blank entry to launch LetMeDoIt action menu

2. Select "change assistant name"

3. Enter "Eliran Wong"

4. Press Escape + r to restart.