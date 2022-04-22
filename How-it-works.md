## This is the quantum circuit used by this program (with buffer accuracy equal 8).

```
      ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐     ┌───┐┌─┐
  q0: ┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├─|0>─┤ H ├┤M├
      └───┘└╥┘     └───┘└╥┘     └───┘└╥┘     └───┘└╥┘     └───┘└╥┘     └───┘└╥┘     └───┘└╥┘     └───┘└╥┘
c0: 8/══════╩════════════╩════════════╩════════════╩════════════╩════════════╩════════════╩════════════╩═
            0            1            2            3            4            5            6            7
```
And this is the same circuit on quantum computer.
![circuit-l2a4czr2](https://user-images.githubusercontent.com/87194023/164630499-d6622d06-9655-4cc9-a63f-aac58a9f2988.png)

This circuit passes one qubit through Hadamard gate, measures it and restarts it. Number of these operations is specified in the accuracy parameter.

