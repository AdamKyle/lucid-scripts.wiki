# Lucid States

Lucid states allows you to add a note tag to the state in which you can increase or decrease a state by x%. For example:

```
<state stat: 'def' amount: 15%, action: 'increase'>
```

This states to increase the defense of a character by 15% when the state this note tag is in is applied. alternatively you can use the keyword `decrease` as well to decrease the stat.

- **stat**: Which stat should we increase?
- **amount**: The percentage in a decimal form, eg: 0.01 is 1%
- **action**: Increase or decrease by the amount set.

Because you might have some states in which you want top keep around until a specified time, you can also pass state Id's to the `Recover All` param (this is an array of state id's). When Recover all is triggered, all states but the ones you specified will be removed.

## Screen Shot:

None To Show