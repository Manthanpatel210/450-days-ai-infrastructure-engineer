# Day 10 Commands — Linux Filesystem 80/20

Run in Ubuntu WSL. Use only the practice directory created below.

## Navigation and hidden files
```bash
pwd
mkdir -p ~/day10-filesystem-lab
cd ~/day10-filesystem-lab
ls -lah
```

## Create a simulated application directory
```bash
mkdir -p app/config app/logs app/releases
touch app/config/app.conf
touch app/logs/app.log
touch app/releases/version.txt
echo "environment=lab" > app/config/app.conf
echo "Application started (practice log)" > app/logs/app.log
echo "version=1.0" > app/releases/version.txt
```

## Find files and directories
```bash
find app -type f -name '*.conf'
find app -type f -name '*.log'
find app -type d -name 'logs'
```

## Inspect file type and metadata
```bash
file app/config/app.conf
stat app/config/app.conf
ls -lah app
```

## Compare disk capacity and directory usage
```bash
df -h
du -sh app
du -h app
```

## Copy, rename and verify
```bash
cp app/config/app.conf app/config/app.conf.backup
mv app/releases/version.txt app/releases/version-current.txt
find app -type f -print
```

## Safe deletion of a known practice file
```bash
rm app/config/app.conf.backup
ls -lah app/config
```

Before any rm command, confirm the current directory and exact target path. Do not use sudo or broad wildcards.
