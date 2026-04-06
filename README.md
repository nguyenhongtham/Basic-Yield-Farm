# Basic-Yield-Farm
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleYieldFarm {
    mapping(address => uint256) public staked;
    mapping(address => uint256) public rewardDebt;

    uint256 public totalStaked;
    uint256 public rewardPerBlock = 0.0001 ether;

    function stake() public payable {
        staked[msg.sender] += msg.value;
        totalStaked += msg.value;
    }

    function claimReward() public {
        uint256 reward = (staked[msg.sender] * rewardPerBlock) / 1e18;
        rewardDebt[msg.sender] += reward;
        payable(msg.sender).transfer(reward);
    }

    function unstake(uint256 amount) public {
        require(staked[msg.sender] >= amount, "Insufficient stake");
        staked[msg.sender] -= amount;
        totalStaked -= amount;
        payable(msg.sender).transfer(amount);
    }
}
