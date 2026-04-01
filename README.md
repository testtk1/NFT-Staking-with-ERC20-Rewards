# NFT-Staking-with-ERC20-Rewards
NFT Staking with ERC20 Rewards
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract NFTStakingReward {
    IERC721 public nft;
    IERC20 public reward;
    mapping(uint256 => uint256) public stakedAt;
    mapping(uint256 => address) public ownerOf;

    constructor(address _nft, address _reward) {
        nft = IERC721(_nft);
        reward = IERC20(_reward);
    }

    function stake(uint256 id) public {
        nft.transferFrom(msg.sender, address(this), id);
        stakedAt[id] = block.timestamp;
        ownerOf[id] = msg.sender;
    }

    function unstake(uint256 id) public {
        require(ownerOf[id] == msg.sender, "Not owner");

        uint256 time = block.timestamp - stakedAt[id];
        uint256 rewardAmount = time * 1e18; // 1 token per second

        reward.transfer(msg.sender, rewardAmount);
        nft.transferFrom(address(this), msg.sender, id);

        delete stakedAt[id];
        delete ownerOf[id];
    }
}
