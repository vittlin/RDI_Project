# RDI_Project
A project as part of the module research data infrastructures of the technical university of Berlin. Topic is to determine wheter code from generative AI is only focusing on the correctness when asking for a fix of a bug. For that we use BugsInPy as submodule and source of examined bugs.

## Cloning the repo
```
git clone --recurse-submodules git@github.com:vittlin/RDI_Project.git
```

## Running
To setup and run bugsinpy on windows, I used these commands:

```cmd
cd BugsInPy
docker build -t bugsinpy .
docker run -dt -v ./framework:/home/bugsinpy/framework -v ./projects:/home/bugsinpy/projects -v ./workspace:/home/workspace -v ../bugs:/home/bugs --name rdi bugsinpy
docker exec -it rdi bash
```

To just run the container after it stopped:
```cmd
docker start rdi
```

Note for requirements.txt:
openai-codex required pip for me (conda did not work). In case of problems you may want to do consider that

Note:
Enter the following command in case of problems with bugsinpy not being the fork
```
git remote set-url origin https://github.com/vittlin/BugsInPy.git
```

## Running a bug
To get and test a bug, I recommend the following setup:
```
bugsinpy-checkout -p keras -i 1 -v 0 -w /home/workspace
bugsinpy-compile -w /home/workspace/keras -e /envs/home/workspace/keras
bugsinpy-test -w /home/workspace/keras -e /envs/home/workspace/keras
```
-e is the location where the python env folder will be stored. In the example, there would be a /envs/home/workspace/keras/envs folder. I would recommend to use a non volume folder so the project compiles and runs faster.