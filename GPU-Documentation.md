GPU states:
* `STATE_RESET` - the entire GPU is RESET.
  * GPU is in `RESET`, no host-GPU commands can be processed, GPU cores are not operating.
  * After several clocks (>2?) in this state,
    * registers and PC are zeroed
* `STATE_IDLE`
  * GPU is not in `RESET`, GPU contents are maintained, no host-GPU commands are in progress, GPU cores are not executing instructions
* `STATE_REQUEST` - GPU has been issued a request from the host
  * GPU is not in `RESET`, GPU contents may be changing, host-GPU commands are in progress, GPU cores are not executing
* `STATE_RUN` - GPU cores run until completion (halt) or until GPU is changed to `IDLE` by host.
  * GPU is not in `RESET`*, GPU contents may be changing, no host-GPU commands can be processed, GPU cores executing or halted
