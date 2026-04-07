# Batch-Token-Sender
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/token/ERC20/IERC20.sol";
import "https://github.com/OpenZeppelin/openzeppelin-contracts/blob/v5.0.0/contracts/access/Ownable.sol";

contract BatchSender is Ownable {
    function sendTokens(address token, address[] calldata recipients, uint256[] calldata amounts) external onlyOwner {
        require(recipients.length == amounts.length, "Length mismatch");
        IERC20 t = IERC20(token);
        for (uint i = 0; i < recipients.length; i++) {
            t.transfer(recipients[i], amounts[i]);
        }
    }
}
