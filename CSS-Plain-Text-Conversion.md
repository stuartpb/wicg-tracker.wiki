http://discourse.wicg.io/t/css-plain-text-conversion/976

A proposal to standardize the conversion of DOM content to plain text based on CSS rules, in the service of being able to standardize mechanisms like [innerText](http://discourse.wicg.io/t/standardizing-innertext/799/2).

## Expected difficulty

User agents have differences around how they handle copying text relative to how it is munged for presentation. See http://perfectionkills.com/the-poor-misunderstood-innerText/#diff-with-textContent.

## Hurdles cleared

Most of the known bikesheddable values have been given sensible defaults and a rule to allow them to be defined by other opinions.

## Browser interest

None yet. https://www.w3.org/Bugs/Public/show_bug.cgi?id=13145#c2 states that "Gecko people seemed pretty unhappy about this kind of complexity and rendering dependence in a DOM property."