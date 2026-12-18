# General enhancements 
{% if isDominoWorkspace %}
{{ fullZensicalProductName }} has the following general enhancements.
{% else %} 
HCL Zensical 3.2.8 has the following general enhancements.
{% endif %}
## Hiding the delegation access warning message

If a user is not using supported access permissions to another person's mail file (delegated mail), HCL Zensical will display a warning message.

This message can be hidden if the administrator adds VOP_GK_FEATURE_311=1 to the note.ini file.

See [Hiding the delegation access warning message](../admin/hiding_delegation_warning_message.md) for Admin docs.

For more information on delegation access, see [What delegation access levels are available?](../user/faq_delegation_access_levels_on_prem.md#unsupported-delegation-levels)


**Parent topic:** [What's new in Zensical 3.2.8?](whats_new_3.2.8/index.md)