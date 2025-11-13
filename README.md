# LP3pract

// SPDX-License-Identifier: UNLICENSED
pragma solidity ^0.8.0;
contract Bank{

    uint256 balance=0;
    address public accOwner;

    constructor(){
        accOwner = msg.sender;
    }

    //deposit
    function Deposit()public payable {
        require(accOwner==msg.sender,"You are not the owner of the account");
        require(msg.value >0,"Amount should be greater than zero!");
        balance +=msg.value;
    }

    //withdraw
    function Withdraw() public payable {
        require(accOwner==msg.sender,"You are not the owner of the account");
        require(msg.value >0,"withdrawl money should be greater than zero!");
        balance -=msg.value;
    }

    //show
    function Showbalnce()public view returns(uint256){
        return balance;
    }
}
