http://discourse.wicg.io/t/css-plain-text-conversion/976

A proposal to standardize the conversion of DOM content to plain text based on CSS rules, in the service of being able to standardize mechanisms like [innerText](http://discourse.wicg.io/t/standardizing-innertext/799/2).

## Expected difficulty

User agents have differences around how they handle copying text relative to how it is munged for presentation. See http://perfectionkills.com/the-poor-misunderstood-innerText/#diff-with-textContent.

## Hurdles cleared

Most of the known bikesheddable values have been given sensible defaults and a rule to allow them to be defined by other opinions.

## Browser interest

No real participation yet - Rick Byers commented in the thread, but that was on the essentially-unrelated `user-select` property.