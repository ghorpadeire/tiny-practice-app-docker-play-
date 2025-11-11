# Docker Basics: What I Actually Did with My HTTP Server

## The Project I Built

So basically, I created a simple HTTP server in Python and containerized it with Docker. Nothing fancy, just three files:

- **app.py**: A basic HTTP server that returns "Hello from inside a container" when you hit it
- **Dockerfile**: This tells Docker how to package my app
- **requirements.txt**: Empty for now (will add dependencies later when needed)

## How the Whole Docker Thing Works

### The Complete Flow I Followed

```bash
docker build -t docker-play .        # Built my image
docker run -p 5000:5000 docker-play  # Ran the container
```

And that's it! My Python server was running inside a container at `localhost:5000`.

What's happening here is actually quite straightforward:
- Take your code (app.py)
- Give Docker instructions (Dockerfile)  
- Create an image (docker-play)
- Run that image as a container

## Breaking Down My Dockerfile

Each line in the Dockerfile has a specific job:

```dockerfile
FROM python:3.13-slim    # Start with Python already installed
WORKDIR /app            # Create and move to /app folder
COPY app.py .          # Copy my code into the container
EXPOSE 5000            # Tell Docker we're using port 5000
CMD ["python", "app.py"]  # Run this when container starts
```

### What Each Line Actually Does:

1. **FROM**: Instead of installing Python from scratch, just use an image that has Python ready
2. **WORKDIR**: Creates `/app` folder and makes it our working directory
3. **COPY**: Takes app.py from my laptop and puts it inside the container
4. **EXPOSE**: Documentation basically - tells others this container uses port 5000
5. **CMD**: The actual command that runs when container starts

## The Build Process Explained

When I ran `docker build -t docker-play .`:

- Docker reads the Dockerfile line by line
- Executes each instruction one by one
- Creates an image called "docker-play"
- The dot (.) means "look for files in current folder"

Simple as that. Now I have an image ready to run.

## Running My Container

The command `docker run -p 5000:5000 docker-play` does this:

- Creates a new container from my image
- Starts Python inside that container
- Maps port 5000 (my machine) to port 5000 (container)

**Port mapping is simple:**
- First 5000: Port on my laptop
- Second 5000: Port inside container
- Without this mapping, can't access the container from outside

## Docker Commands I'm Using Now

```bash
# Build image from Dockerfile
docker build -t docker-play .

# Run container with port mapping
docker run -p 5000:5000 docker-play

# See what's running
docker ps

# Stop a container
docker stop <container_id>

# Clean up stopped container
docker rm <container_id>

# See all images
docker images

# Delete an image
docker rmi docker-play
```

That's all the commands needed for basic Docker work.

## Main Things I Learned

1. **Container = Isolated Environment**: My app runs separately from everything else on my system
2. **Same Dockerfile = Same Result**: Build multiple times, get same image
3. **Works Anywhere**: This container will run on any machine with Docker
4. **Dead Simple**: Just two commands - build and run

---

## Mistakes I Made (Good Learning)

### Docker Desktop Not Running
**What happened:** Got some `dockerDesktopLinuxEngine/_ping` error  
**Fix:** Simply started Docker Desktop first

### Typed Dockerfile Commands in Terminal
**What I did:** Was typing `FROM python:3.13-slim` directly in terminal  
**Learning:** These commands go inside a file called Dockerfile, not in terminal

### Python Syntax Error  
**The mistake:** Had a typo - wrote `Class` instead of `class`  
**What I learned:** Errors show up same as regular Python. But after fixing code, need to rebuild the image - can't just save and run like normal Python

Good thing I made these mistakes now - won't repeat them in actual projects!
