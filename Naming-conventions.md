Class instantiation (__init__ call chain) shall not perform SCPI queries.

* Class methods shall be named verb_noun()
* Class SCPI attributes must have both read and write form
* Booleans shall have "is", "has", "enabled", or similar in the name, indicating a Yes/No, True/False value. Do not use "enable" or "use" as that is verbs that indicate a method.
* Attributes with SCPIcapitalization are reserved for SCPICmdNodes
* Methods named get_...() shall not change instrument state, and preferably not invoke SCPI queries. use query_...() in such a case.

Try to use similar terminology as the underlying SCPI commands, unless it's cludgey.

Synonyms to be considered
* active, enabled, state
* visible, displayed, show(n), hidden
* create, add, make, (insert)
* delete, remove, erase

## Bad names
* make_active() -> set_active?, make_trace_active(), select_trace()
* enabled (should be is_enabled)
* Sweep.step (what does this attribute do??)
* delete() -> delete_trace()
* Trace.is_active() + Trace.make_active(). is_active indicates an attribute, not method. check_if_active() ??
We can't have an is_active attribute, since is_active = False doesn't work.

## Random internet quotes

> try to use noun_adj because it conforms to what I use for functions. When I write functions I tend to use verb_noun_adj, for instance: 

http://softwareengineering.stackexchange.com/questions/33532/naming-conventions-for-variables
>     Variables represent objects in the real world, so they should be named with a noun.
>     Types represent categories of objects in the real world, so they, too, should be named with a noun.
>     Functions and methods represent actions in the real world, so they should be named with a verb.
>     Booleans should have an "is", "has", "must be" or something alike in their names. This is true for both boolean variables and functions/methods returning booleans.
>     Don't encode types in names. Over the course of a decade of adding features and fixing bugs, types often change. It's clumsy, error-prone, and often quite impossible to change variable names accordingly.
>     Avoid abbreviations except where they are really obvious and very common. (Yes, I know this one's quite fuzzy. Still, it had to be said.)


    Use Add when an existing item is going to be added to a target, Use Create when a new item is being created and added to a target.
    Use Remove when an existing item is going to be removed from a target, Use delete when an item is going to be removed permanently.
    Pair AddXXX methods with RemoveXXX and Pair CreateXXX methods with DeleteXXX methods, but do not mix them.


## Naming convention resources
* https://www.python.org/dev/peps/pep-0008/
* http://softwareengineering.stackexchange.com/questions/119345/meaningful-concise-method-naming-guidelines
* http://softwareengineering.stackexchange.com/questions/184862/how-to-name-a-variable-when-the-word-is-both-a-noun-and-a-verb
* http://softwareengineering.stackexchange.com/questions/33532/naming-conventions-for-variables
* http://stackoverflow.com/questions/36504357/should-variable-names-have-adjectives-before-or-after-the-noun