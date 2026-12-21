# Reinforcement Learning-Based Competitive Pricing Optimization

## 1. Introduction

Reinforcement Learning is a type of Machine Learning that helps an agent learn by interacting with an environment and receiving rewards. In this project, Reinforcement Learning is used to optimize delivery fee pricing between two competing food delivery platforms.

## 2. Project Description

This project focuses on two competing food delivery platforms, Platform A and Platform B. Both platforms select different delivery fees to attract customers and increase their profits. A market simulator is developed to calculate customer demand, revenue, and profit. Using Q-Learning, both platforms learn the best delivery fee strategies through repeated interactions.

## 3. Objectives

- To define two competing food delivery platforms.
- To identify different delivery fee actions.
- To develop a customer demand model.
- To simulate customer orders, revenue, and profit.
- To implement a Reinforcement Learning algorithm.
- To compare rewards and profits of both platforms.
- To identify the optimal pricing strategy.

## 4. Business Environment

The project considers two competing food delivery platforms.

**Platform A:** A food delivery service that attracts customers by offering different delivery fees.

**Platform B:** Another food delivery service that competes with Platform A by changing its delivery fees.

Both platforms aim to attract more customers and maximize their profits.

## 5. Delivery Fee Actions

Both platforms can choose from three delivery fee actions:

1. Low Delivery Fee
2. Medium Delivery Fee
3. High Delivery Fee

These actions help the platforms understand how different pricing strategies affect customer demand and profit.

## 6. Customer Demand Model

The customer demand model calculates the number of orders received by each platform based on its delivery fee and the competitor's delivery fee.

- Lower delivery fees may attract more customers.
- Higher delivery fees may reduce customer demand.
- Competitive pricing helps platforms attract more orders.

## 7. Market Simulator

The market simulator creates a business environment for both platforms.

It calculates three important factors:

- **Customer Demand:** Number of orders received by each platform.
- **Revenue:** Total income earned from customer orders and delivery fees.
- **Profit:** Revenue remaining after subtracting operating costs.

The simulator helps compare different pricing strategies.

## 8. Reinforcement Learning Algorithm

Q-Learning is used as the Reinforcement Learning algorithm in this project.

It helps both platforms learn the best delivery fee strategy through repeated interactions.

The main steps are:

1. Observe the current market situation.
2. Select a delivery fee action.
3. Calculate customer demand and profit.
4. Receive a reward based on performance.
5. Update the Q-Table.
6. Repeat the process to improve pricing decisions.

## 9. Tools and Technologies Used

- **Python:** Used to develop the project and implement the algorithm.
- **Jupyter Notebook:** Used to write and execute Python programs.
- **Visual Studio Code:** Used for project development and code management.
- **NumPy:** Used for numerical calculations.
- **Pandas:** Used to organize and analyze simulation data.
- **Matplotlib:** Used to create graphs and visualize results.

## 10. Implementation

The project is implemented using Python.

The implementation includes:

1. Creating two food delivery platforms.
2. Defining delivery fee actions.
3. Developing the customer demand model.
4. Building the market simulator.
5. Implementing the Q-Learning algorithm.
6. Training both platforms through repeated interactions.
7. Calculating rewards, revenue, and profits.

## 11. Results and Evaluation

The performance of both platforms is evaluated based on:

- Customer demand comparison.
- Revenue comparison.
- Profit comparison.
- Reward comparison.
- Learning performance over repeated interactions.

The results help identify the most effective delivery fee strategy for both platforms.

## 12. Applications

1. Food delivery platforms.
2. E-commerce pricing systems.
3. Online shopping platforms.
4. Dynamic pricing systems.
5. Competitive business strategies.

## 13. Conclusion

This project demonstrates how Reinforcement Learning can optimize delivery fee pricing between two competing food delivery platforms. By using Q-Learning, both platforms learn suitable pricing strategies based on customer demand and market conditions. This approach helps improve pricing decisions and maximize business profits.
