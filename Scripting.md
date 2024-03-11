# Create your own script
Faultycat has its own firmware that works with serial commands. This configures the characteristics to work with. Once you open a terminal, you can use the command `help`, which shows an output:
```bash
FaultyCat Commands:
- <empty to repeat last command>
- [h]elp
- [a]rm
- [d]isarm
- [p]ulse
- [en]able_timeout
- [di]sable_timeout
- [f]ast_trigger
- [in]ternal_hvp
- [ex]ternal_hvp
- [conf]ig: pulse_time=5, pulse_power=0.012200
- [t]oggle_gp1
- [s]tatus
- [r]eset
```

With the first letter shown between *[]*, we can send it as a command. To demonstrate the functionality, we create an example CLI application to automate injections.

# FaultyCMD
This script, written in Python, creates an interface to communicate with the serial commands of the firmware. This project has some files that deal with some features.

## Modules - UART
These files create a UART class with the handler and connection to the serial port of the board.

## Modules - ConfigBoard
These files contain descriptions and classes with the commands and the status of the board.

## Modules - CmdInterface
This file handles the CLI commands to configure and start the fault injection process.

## Modules - Worker
These files contain the logic to create the attack. In the *start_faulty_attack* function, it has the logic for the attack.

### How start_faulty_attack works

```mermaid
sequenceDiagram
    participant FaultyCMD
    participant FaultyCat
    

    FaultyCMD->>FaultyCat: Open serial COM
    FaultyCMD->>FaultyCat: Send Disarm command
    FaultyCMD->>FaultyCat: Send Arm command
    FaultyCMD->>FaultyCat: Loop for n pulses
        loop Send the pulse and wait to send the next one
            FaultyCMD->>FaultyCat: Send the Pulse
            FaultyCMD->>FaultyCat: Wait the time between pulse
        end
    FaultyCMD->>FaultyCat: End loop for
    FaultyCMD->>FaultyCat: Send Disarm command
    FaultyCMD->>FaultyCat: Close serial COM
```

## faultycmd
This files handle the scripting call with arguments and the call the function to configure based on the parammeters when is called in terminal.

# How can writte my attack
If you want to create a feature or modify some logic with attack process, you need to modify the `start_faulty_attack` function.
```python
def start_faulty_attack(self):
    try:
        self.board_uart.open()
        time.sleep(0.1)
        typer.secho("Board connected.", fg=typer.colors.GREEN)
        typer.secho("[*] ARMING BOARD, BE CAREFULL!", fg=typer.colors.BRIGHT_YELLOW)
        self.board_uart.send(self.board_configurator.board_commands.COMMAND_DISARM.value.encode("utf-8"))
        time.sleep(1)
        self.board_uart.send(self.board_configurator.board_commands.COMMAND_ARM.value.encode("utf-8"))
        
        typer.secho("[*] ARMED BOARD.", fg=typer.colors.BRIGHT_GREEN)
        time.sleep(1)
        typer.secho(f"[*] SENDING {self.pulse_count} PULSES.", fg=typer.colors.BRIGHT_GREEN)
        for i in range(self.pulse_count):
            typer.secho(f"\t- SENDING PULSE {i+1} OF {self.pulse_count}.", fg=typer.colors.BRIGHT_GREEN)
            self.board_uart.send(self.board_configurator.board_commands.COMMAND_PULSE.value.encode("utf-8"))
            time.sleep(self.pulse_time)
        
        typer.secho("DISARMING BOARD.", fg=typer.colors.BRIGHT_YELLOW)
        self.board_uart.send(self.board_configurator.board_commands.COMMAND_DISARM.value.encode("utf-8"))
        self.board_uart.close()
        typer.secho("BOARD DISARMING.", fg=typer.colors.BRIGHT_YELLOW)
    except Exception as e:
        typer.secho(f"Error: {e}", fg=typer.colors.BRIGHT_RED)
```

In this function we have some calls from the others files like `ConfigBoard.py` and `UART.py`.
- UART.py
    - self.board_uart.open()
    - self.board_uart.send()
    - self.board_uart.close()
- ConfigBoard.py
    - self.board_configurator.board_commands.COMMAND_DISARM.value
    - self.board_configurator.board_commands.COMMAND_ARM.value
    - self.board_configurator.board_commands.COMMAND_PULSE.value

In the *ConfigBoard.py* file, the class **Commmands** has the list of the available commmands, depending the logic you want is the command that you need, to call the value need to call as: `self.board_configurator.board_commands.COMMAND_DISARM.value` and econde to send to serial as bytes, so the final commands is: `self.board_configurator.board_commands.COMMAND_DISARM.value.encode('utf-8')`


