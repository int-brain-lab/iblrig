*****************
Deprecation Notes
*****************


8.30.0: Inter-Trial Interval and Exit State
===========================================

With release 8.30.0 of IBLRIG, the inter-trial interval (ITI) is split between the Bpod and the host computer. The last
state of each trial, ``exit_state``, lasts 0.5 s and the host computer waits for the rest of ``ITI_DELAY_SECS``.
Previously, ``exit_state`` lasted the full ``ITI_DELAY_SECS`` and the host's wait came on top of it, so the ITI didn't
match ``ITI_DELAY_SECS``. The default value of ``ITI_DELAY_SECS`` changed from 0.5 s to 1.0 s.

If your custom task inherits from :py:class:`~iblrig.base_choice_world.ChoiceWorldSession` and overrides
:py:meth:`~iblrig.base_choice_world.ChoiceWorldSession.get_state_machine_trial`, change the exit state's timer from
``ITI_DELAY_SECS``:

.. code-block:: python

    sma.add_state(
        state_name='exit_state',
        state_timer=self.task_params.ITI_DELAY_SECS,
        output_actions=[('BNC1', 255)],
        state_change_conditions={'Tup': 'exit'},
    )

to 0.5 s:

.. code-block:: python

    sma.add_state(
        state_name='exit_state',
        state_timer=0.5,
        output_actions=[('BNC1', 255)],
        state_change_conditions={'Tup': 'exit'},
    )

Also check the ``ITI_DELAY_SECS`` set in your task's ``task_parameters.yaml``: it now defines the whole ITI.

Each trial's state machine is now validated before it is run. A task raises a ``ValueError`` if no state moves to
``'exit'`` on ``Tup``, if such states have differing timers, or if they don't raise BNC1. A warning is logged if the exit
state doesn't last 0.5 s, or if any state moves to ``'exit'`` on an event other than ``Tup``. See
:doc:`/reference/iti` for the ITI across versions of IBLRIG.


8.28.0: Handling of Camera and Initial Delay
============================================

With release 8.28.0 of IBLRIG, handling of the camera initialization and the session's initial delay has been moved out of :py:class:`~iblrig.base_choice_world.ChoiceWorldSession`'s state machine definition.

Previously, :py:meth:`~iblrig.base_choice_world.ChoiceWorldSession.get_state_machine_trial` would define the first trials as such:

.. code-block:: python

    def get_state_machine_trial(self, i):
        # we define the trial number here for subclasses that may need it
        sma = self._instantiate_state_machine(trial_number=i)

        if i == 0:  # First trial exception start camera
            session_delay_start = self.task_params.get('SESSION_DELAY_START', 0)
            log.info('First trial initializing, will move to next trial only if:')
            log.info('1. camera is detected')
            log.info(f'2. {session_delay_start} sec have elapsed')
            sma.add_state(
                state_name='trial_start',
                state_timer=0,
                state_change_conditions={'Port1In': 'delay_initiation'},
                output_actions=[('SoftCode', SOFTCODE.TRIGGER_CAMERA), ('BNC1', 255)],
            )  # start camera
            sma.add_state(
                state_name='delay_initiation',
                state_timer=session_delay_start,
                output_actions=[],
                state_change_conditions={'Tup': 'reset_rotary_encoder'},
            )
        else:
            sma.add_state(
                state_name='trial_start',
                state_timer=0,  # ~100µs hardware irreducible delay
                state_change_conditions={'Tup': 'reset_rotary_encoder'},
                output_actions=[self.bpod.actions.stop_sound, ('BNC1', 255)],
            )  # stop all sounds

        # [...]

This has been reduced to the following:

.. code-block:: python

    def get_state_machine_trial(self, i):
        # we define the trial number here for subclasses that may need it
        sma = self._instantiate_state_machine(trial_number=i)

        # Signal trial start and stop all sounds
        sma.add_state(
            state_name='trial_start',
            state_timer=0,  # ~100µs hardware irreducible delay
            state_change_conditions={'Tup': 'reset_rotary_encoder'},
            output_actions=[self.bpod.actions.stop_sound, ('BNC1', 255)],
        )

        # [...]

If your custom task inherits from :py:class:`~iblrig.base_choice_world.ChoiceWorldSession` and overrides :py:meth:`~iblrig.base_choice_world.ChoiceWorldSession.get_state_machine_trial` adapt it accordingly.
