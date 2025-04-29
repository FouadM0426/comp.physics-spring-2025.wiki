Class work 
```python
class CircuitSolver():
  def __init__(self, R1, R2):
    self.R1 = R1
    self.R2 = R2
  def series(self):
    res = self.R1 + self.R2
    return res 
  def parallel(self):
    resp = 1/(1/self.R1 + 1/self.R2)
    return resp
  def print1(self):
    p = (f'Total Resistance = {self.series()}')
    return p
  def print2(self):
    p = (f'Total Resistance = {self.parallel()}')
    return p
print(p)
```