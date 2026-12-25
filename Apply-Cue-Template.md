[Home](Home) · [Scripts](Scripts) · [Compatibility](Compatibility)

# Apply Cue Template

QLab 4 and 5 · 4.1.1 · Edit only

Select test cues and run the Apply Cue Template Recall. `TEMPLATE_LIST_NAME` names the source list containing the templates. It defaults to `Script Files`. Use a unique list name. Verify the template group and compare inputs, outputs, crosspoints and gangs before saving. See [Audio Matrix](Audio-Matrix).

For a fixed preset, uncomment and edit these assignments in the existing Recall. Confirm the named template exists first.

```applescript
set TEMPLATE_NAME to "Default"
set ROUTING_MODE to "skip_master"
set TEMPLATE_POPUP to false
set AUTO_ADAPT_ROUTING to false
```

Strict matching disables automatic adaptation. Other modes include `all`, `skip_outputs`, `skip_inputs_master` and `skip_crosspoints`. Check `PRESERVE_INPUT_LEVELS` and `COPY_GANGS` before applying to a mixed selection.
