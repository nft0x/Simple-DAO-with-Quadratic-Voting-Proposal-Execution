# Simple-DAO-with-Quadratic-Voting-Proposal-Execution
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/Ownable.sol";

contract QuadraticDAO is Ownable {
    struct Proposal {
        string title;
        uint256 forVotes;
        uint256 againstVotes;
        uint256 endTime;
        bool executed;
    }

    Proposal[] public proposals;
    mapping(address => uint256) public votingPower; // set via token or staking

    event ProposalCreated(uint256 id, string title);
    event Voted(uint256 proposalId, address voter, bool support, uint256 weight);

    constructor(address initialOwner) Ownable(initialOwner) {}

    function createProposal(string memory title, uint256 durationDays) external onlyOwner {
        uint256 id = proposals.length;
        proposals.push(Proposal({
            title: title,
            forVotes: 0,
            againstVotes: 0,
            endTime: block.timestamp + durationDays * 1 days,
            executed: false
        }));
        emit ProposalCreated(id, title);
    }

    function vote(uint256 proposalId, bool support, uint256 power) external {
        Proposal storage p = proposals[proposalId];
        require(block.timestamp < p.endTime, "Voting ended");
        uint256 weight = sqrt(power); // Quadratic voting
        if (support) p.forVotes += weight;
        else p.againstVotes += weight;
        emit Voted(proposalId, msg.sender, support, weight);
    }

    function execute(uint256 proposalId) external onlyOwner {
        Proposal storage p = proposals[proposalId];
        require(block.timestamp >= p.endTime, "Too early");
        require(!p.executed, "Already executed");
        p.executed = true;
        // Add custom execution logic (e.g., call other contracts)
    }

    function sqrt(uint256 x) internal pure returns (uint256) {
        uint256 z = (x + 1) / 2;
        uint256 y = x;
        while (z < y) {
            y = z;
            z = (x / z + z) / 2;
        }
        return y;
    }
}
