Inter-Trial Interval (ITI)
==========================

The inter-trial interval (ITI) is the period from the stimulus offset to the start of the next trial. Its duration is set by
the task parameter ``ITI_DELAY_SECS``: 1.0 s by default and 1.5 s for ``_iblrig_tasks_ImagingChoiceWorld``. The screen
doesn't change between the ITI and the next trial's quiescent period: it stays grey until the next stimulus onset.

.. figure:: img/iti.svg
   :width: 100%
   :alt: Timeline of the ITI: from the stimulus offset to the start of the next trial, followed by the quiescent period.


Why the ITI changed
-------------------

The ITI is timed partly by the Bpod and partly by the host computer, which waits between two trials. Before IBLRIG 8.30.0,
the host computer calculated this wait incorrectly, so the actual ITI didn't match ``ITI_DELAY_SECS`` (see
`issue #839 <https://github.com/int-brain-lab/iblrig/issues/839>`_). IBLRIG 8.15.6 lowered ``ITI_DELAY_SECS`` from 1.0 s to
0.5 s, aiming for an ITI of 1.0 s. Because of the bug, the ITI dropped to about 0.5 s instead. IBLRIG 8.30.0 fixes the
calculation and resets ``ITI_DELAY_SECS`` to 1.0 s.


ITI across versions of IBLRIG
-----------------------------

The intended ITI is 1.0 s for all tasks except ImagingChoiceWorld (1.5 s). The actual ITI was:

.. list-table::
   :header-rows: 1
   :widths: 20 20 20 20 20

   * - IBLRIG version
     - ChoiceWorld tasks (default)
     - ImagingChoiceWorld
     - neuroModulatorChoiceWorld
     - habituationChoiceWorld
   * - < 8.0.0
     - increasing from ~1.0 s to ~1.5 s over the session
     - –
     - –
     - –
   * - 8.0.0 – 8.15.5
     - ~1.5 s
     - ~2.5 s
     - ~1.0 s
     - ~0.95 s
   * - 8.15.6 – 8.29.x
     - ~0.5 s
     - ~2.5 s
     - ~0.5 s
     - ~0.95 s
   * - ≥ 8.30.0
     - 1.0 s
     - 1.5 s
     - 1.0 s
     - 1.0 s

The affected sessions are flagged by the Alyx data notices *Task ITI gradually increases*, *Incorrect ITI (1.5s)* and
*Incorrect ITI (0.5s)*. ``brainbox.io.one.load_iti`` returns the actual ITI of each trial for sessions of any version.
The exception is habituation sessions extracted with ibllib < 2.27.0, which need to be extracted again. From ibllib 4.2.0,
the Task QC metric ``check_iti_delays`` tests against the intended ITI, so sessions acquired with IBLRIG < 8.30.0 are
expected to fail it.

For custom tasks that define their own state machine, see the :doc:`deprecation notes <deprecation_notes>` for 8.30.0.
