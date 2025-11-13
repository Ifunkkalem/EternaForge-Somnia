// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract EternaForge {
    string public name = "EternaForge";
    string public symbol = "ETRN";
    uint256 public totalSupply = 1000000 * 10**18;
    address public owner;
    mapping(address => uint256) public balanceOf;

    constructor() {
        owner = msg.sender;
        balanceOf[owner] = totalSupply;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    function transfer(address to, uint256 amount) public returns (bool) {
        require(balanceOf[msg.sender] >= amount, "Insufficient balance");
        balanceOf[msg.sender] -= amount;
        balanceOf[to] += amount;
        return true;
    }

    function mint(uint256 amount) public onlyOwner {
        totalSupply += amount;
        balanceOf[owner] += amount;
    }
}
