Welcome to the 73772121162 wiki!
# ASSIGNMENT 1

Q1: Visualization

1.Download and install Virtual Box

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/c3574538-09e3-4b86-999d-4ba5a85e0239)


2.Download the Ubuntu VM from osboxes.org

a.Image: Ubuntu 23.10 Mantic Minotaur

b.Type: VirtualBox (VDI) 64bit

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/21049f24-c7e9-4d48-857e-7bca03300a1a)


3.Import the Ubuntu VM in the virtual box by creating a new VM

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/a2b63525-e66b-42f9-bb7b-8bf456a59743)


4.The screenshot of the login screen of the Ubuntu OS

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/5dde0ca1-97f1-49d4-a80f-2c9612cf20ef)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/ddb59b31-e111-4289-a0ae-2d9d9d9d22fe)


Q2: Git + GitHub

1.Install Git in the Ubuntu VM

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/c79da3bb-bd2c-491b-a84d-0d08d7128d6a)


2.Create GitHub account with personal mail ID

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/2400431b-e069-416e-86bf-b41a33acf109)


3.Create a remote repo in Github account with the name as register_number

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/216498a3-fd6e-49f0-9c95-885f9bd89d0c)


4.Create a file with in the format register_number.txt:

a.Name:

b.Department:

c.Year:

d.Register Number:

e.Area of Interest:

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/64aa2fbd-c662-45d1-aa98-269dab4a2d68)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/598f0106-822b-4c22-aa92-58b6b36e9d20)

5.Add the file to the staging area.
6.Commit the file to the repo.
7.Push the file to the remote repo.

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/a3283c4b-e574-4613-8aa6-5fd22c4fa799)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/3b178cc9-db41-49fe-bfea-d32b8f148798)


Q3: Jenkins

1.Download and install Jenkins in the Ubuntu VM

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/f9d914cd-a49b-4afe-9410-4212d861e0f0)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/c3e77a89-1ace-407d-b31f-5410352919dc)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/25e01ec6-e6b3-4757-ab1c-52839483e51e)

2.Configure Jenkins with the user name of your register number and take the screenshot of the homepage

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/8098177f-f707-4de0-8d55-39b3bbcf6143)

3.Create a freestyle project with the name of REGISTER_NUMBER_CI_JOB to display your register number using echo command

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/81ae2d07-79f3-4215-8340-896b883532d7)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/bb1eec02-3f76-42c1-904b-2d2a03229911)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/37c2c45f-d831-44bb-b578-634e7d5f0eb3)

Q4: Create react app

1.Create a basic react app

![version](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/7036aebb-91d9-4c9e-8838-b99d0f38c9f2)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/7d873b39-e3ad-4cd2-afbc-a1f3262c9bfb)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/b00ff819-5a96-49b4-9e2b-85de627f41ad)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/6b79a865-18da-4024-943a-69e6694332c9)

2.Edit the app to display the below mentioned details:

a.Name:

b.Department:

c.Year:

d.Register Number:

e.Area of Interest:

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/677d3cb7-d97c-4547-bfc2-93a026cdc468)

3.Testing the app locally

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/71e2a05a-6d7a-43fa-bdb0-9e7bda378761)

4.Deploy the same app in Github Pages

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/ee0c2227-d58b-4e06-bcdd-ff9cfc69f6b7)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/20c73a6b-68f1-4eb1-a5a5-58c9dceb78fe)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/4eaa2503-40a6-46ce-8e05-21fa0b3482d7)

Q5: Deploy the app in Github Pages via Jenkins

1.Create a new freestyle job in Jenkins with the name of REGISTER_NUMBER_REACT_JOB

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/9678dfc1-5575-46ba-9929-2007c6a55107)

2.Automate the deployment of above created code in this job. The job should be successfully executed

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/184cfb2f-ce26-42d9-b1c0-2c91e5b394eb)

![image](https://github.com/Megadharshinisivakumar/73772121162/assets/146860852/880c0657-4d25-42fa-9751-9b1bc0f89425)


