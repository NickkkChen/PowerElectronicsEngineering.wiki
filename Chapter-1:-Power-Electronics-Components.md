This chapter captures most of the components used in power electronics system and provides a good guideline on how to learn understand, and uses these components



# MOSFET
## SiC MOSFET
Open Cree website: https://www.wolfspeed.com/products/power/sic-mosfets/.
![image](https://user-images.githubusercontent.com/125828961/219972625-61f3da0d-afb8-44d2-b36e-dcc3cbd41139.png)
Take the breakdown voltage as an example, can you explain to me:
1. what does blocking voltage mean? 
2. Why is there a block voltage limit of MOSFET? why is it not infinite? 
3. If voltage reaches this voltage, what would happen?
4. How to make it higher or lower? and what are the limitations and trade-offs?

We should ask ourselves the above questions for all parameters in the above table and in the datasheet.
Here I prepare a table for all parameters of MOSFET. And please do this exercise and fill it up.
 
C3M0065100K datasheet: https://assets.wolfspeed.com/uploads/2020/12/c3m0065100k.pdf
![image](https://user-images.githubusercontent.com/125828961/219977337-fb2c9b51-d6e4-4d1f-aca5-e492d09a588c.png)
| Symbol | Question | Answer |
| :---         |     :---       |         :---  |
| VDSmax   | what does the parameter mean?     | fill up    |
|      | Why is there a block voltage limit of MOSFET? why is it not infinite?       | fill up      |
|      | If voltage reaches this voltage, what would happen?       | fill up      |
|      | How to make it higher or lower? and what are the limitations and trade-offs?       | fill up      |Why there is a specific testing condition? How would the testing condition affect the result? | fill up      |
| VGSmax   | what does the parameter mean?     | fill up    |
|      | Why is there a gate voltage limit of MOSFET? why is it not infinite?       | fill up      |
|      | If voltage reaches this voltage, what would happen?       | fill up      |
|      | How to make it higher or lower? and what are the limitations and trade-offs?       | fill up      |
|      | Why there is a specific testing condition? How would the testing condition affect the result? | fill up      |
|      | Why there is a dynamic limit and statics limit? | fill up      |
| VGSop    | fill up by you | fill up by you    |
| ID    | fill up by you | fill up by you    |

Please follow the datasheet parameter table and curves and fill up all your questions and answers for your question.

Voltage blocking capability: 
1. Voltage vs FIT
*  ![download](https://github.com/user-attachments/assets/56328a28-c80f-40b1-bdc5-b0c9e7beaa0c)
*  https://www.wolfspeed.com/knowledge-center/article/a-designers-guide-to-silicon-carbide-quality-qualification-and-long-term-reliability/
2. avalanching voltage at different temp, across different die
3. avalanching energy characterization







# Gate Drive
# Magnetics
# Thermal System
# Mechanical system