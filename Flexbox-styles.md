The flexbox styles were added crudely in April 2017 as a proof of concept for the new Cannabis Culture section front. LESS could (and should have) been leveraged more in creating these styles. That said, I think the styles are solid and won't break in production.

These styles follow the current RG conventions from Wiffle. This means the widths are rigid and don't "flex" using percentages, as many flex styles do. This is fine, as I am most interested in modifying order, not size.

What you need to know:

* Everything is name-spaced (crudely) with bdf (Bulldog Flexbox)
* I tried to ensure that these styles support back to IE 10 (see: [issue](https://github.com/registerguard/tracker/issues/627) for more)
* We default to no grow and no shrink - with this and a set flex-basis (300px, etc.) we get set column widths similar to wiffle
* We default to column direction for mobile and no basis so that we don't have set heights, switch to rows on B and set the basis for column widths
* The vertical rules are handled differently than in wiffle (see: [issue](https://github.com/registerguard/tracker/issues/627#vertical-rules) for more)
* The sizing and rows follow typical wiffle media queries (665 & up, 1005 & up, etc.) while the order and vertical rules are locked in to specific breakpoints (664-1004, 1005-1344, etc.) --- I did this to maximize the efficiency of adding classes to divs, since the order and vertical rules are highly connected to specific breakpoints, while the sizing can be inherited
* We go from -4 to positive 4 for order, which defaults to 0, just in case there's some crazy re-ordering needed (though it was not needed on the cannabis section front, I think we just used 1,2,3)

For more, check out: https://github.com/registerguard/tracker/issues/627

*** **[Known bugs](https://github.com/registerguard/tracker/issues/627#issuecomment-295956372)** ***