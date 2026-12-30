# Day 14 Interview Preparation — Linux Services & systemd

Answer aloud before reading each model answer.

## 1. What is a Linux service?
A background program that provides a system or application function, such as remote access or web serving.

## 2. What is systemd?
A system and service manager that starts and manages services and other units on many Linux distributions.

## 3. What is systemctl?
A command-line utility for inspecting and controlling systemd units.

## 4. What is the difference between active and enabled?
Active describes the current runtime state. Enabled describes whether a service is configured to start automatically at boot.

## 5. How do you check a service's status?
Use `systemctl status service-name`.

## 6. How do you inspect logs for a service?
Use `journalctl -u service-name`.

## 7. What is the difference between start and enable?
Start runs the service now. Enable configures it to start automatically during boot.

## 8. What does enable --now do?
It enables the service for boot and starts it immediately.

## 9. Why should you be careful restarting SSH?
If SSH fails to restart or its configuration is invalid, remote access may be lost. Ensure an alternate recovery path and validate configuration before changes.

## 10. What would you do if a service failed?
Check the service status, inspect logs, verify configuration and dependencies, check related ports/resources and recent changes, then plan a safe corrective action with a recovery path.

## Practical interview task
Explain how you would investigate an unavailable service on an Ubuntu server without immediately restarting it.

Do not claim production experience based on this learning lab.
