# Racing-Machinez
## What is it
Racing-Machinez is a project that allows you to connect car cluster to computer. 
It allows to display speed, revs and current gear. You could watch how it looks at current state under following 
[link](https://www.youtube.com/watch?v=7CsQD7J8HVk)
## How it works
.NET application reads state of game and sends it through COM port to Arduino controller, which parses message and displays proper information on cluster. 
### System architecture
![System Architecture](https://cloud.githubusercontent.com/assets/24436849/20979130/d727eeee-bcab-11e6-973f-4e2bcc0c575d.png)

### Windows part

### Device part