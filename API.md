## WrIterator

iterable class, to loop through and slice data set easily.

### API

- next(): return next data 
- **slice(begin,end)**: return a iterable slice of the data


```python
r = WrIterator('train') ## or 'test'
for d in r.slice(1,100):
    print d.label  ## 'test' won't has this.
    print d.html
```