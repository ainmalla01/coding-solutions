# Climbing the Leaderboard

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

An arcade game player wants to climb to the top of the leaderboard and track their ranking. The game uses [Dense Ranking](https://en.wikipedia.org/wiki/Ranking#Dense_ranking_.28.221223.22_ranking.29), so its leaderboard works like this:  
  
- The player with the highest score is ranked number $1$ on the leaderboard. 
- Players who have equal scores receive the same ranking number, and the next player(s) receive the immediately following ranking number.


**Example**  

$ranked = [100, 90, 90, 80]$   
$player = [70, 80, 105]$  

The ranked players will have ranks $1$, $2$, $2$, and $3$, respectively.  If the player's scores are $70$, $80$ and $105$, their rankings after each game are $4^{th}$, $3^{rd}$ and $1^{st}$. Return $[4, 3, 1]$.

**Function Description**  

Complete the *climbingLeaderboard* function in the editor below.  

climbingLeaderboard has the following parameter(s):  

- *int ranked[n]*: the leaderboard scores  
- *int player[m]*: the player's scores  

**Returns**  

- *int[m]:*  the player's rank after each new score

**Input Format**

The first line contains an integer $n$, the number of players on the leaderboard. 		
The next line contains $n$ space-separated integers $ranked[i]$, the leaderboard scores in decreasing order. 		
The next line contains an integer, $m$, the number games the player plays. 		
The last line contains $m$ space-separated integers $player[j]$, the game scores.

**Constraints**

* $1 \le n \le 2 \times 10^5$
* $1 \le m \le 2 \times 10^5$
* $0 \le ranked[i] \le 10^9$ for $0 \le i < n$
* $0 \le player[j] \le 10^9$ for $0 \le j < m$
* The existing leaderboard, $ranked$, is in *descending* order.
* The player's scores, $player$, are in *ascending* order.

**Subtask**

For $60\%$ of the maximum score:

* $1 \le n \le 200$
* $1 \le m \le 200$

**Output Format**

## Solution

**Language:** JavaScript  
**Runtime:** N/A  
**Memory:** N/A  
**Submitted:** 2026-12-03T13:59:42.419Z  

```js
'use strict';

const fs = require('fs');

process.stdin.resume();
process.stdin.setEncoding('utf-8');

let inputString = '';
let currentLine = 0;

process.stdin.on('data', function(inputStdin) {
    inputString += inputStdin;
});

process.stdin.on('end', function() {
    inputString = inputString.split('\n');

    main();
});

function readLine() {
    return inputString[currentLine++];
}

/*
 * Complete the 'climbingLeaderboard' function below.
 *
 * The function is expected to return an INTEGER_ARRAY.
 * The function accepts following parameters:
 *  1. INTEGER_ARRAY ranked
 *  2. INTEGER_ARRAY player
 */

function climbingLeaderboard(ranked, player) {

    // Step 1: Remove duplicate leaderboard scores
    let uniqueRanked = [...new Set(ranked)];

    // Step 2: Store the results
    let result = [];

    // Step 3: Start from the lowest leaderboard score
    let i = uniqueRanked.length - 1;

    // Step 4: Process player scores (already ascending)
    for (let score of player) {

        // Move pointer while player beats or matches leaderboard scores
        while (i >= 0 && score >= uniqueRanked[i]) {
            i--;
        }

        // Calculate rank
        result.push(i + 2);
    }

    return result;
}

function main() {
    const ws = fs.createWriteStream(process.env.OUTPUT_PATH);

    const rankedCount = parseInt(readLine().trim(), 10);

    const ranked = readLine().replace(/\s+$/g, '').split(' ').map(rankedTemp => parseInt(rankedTemp, 10));

    const playerCount = parseInt(readLine().trim(), 10);

    const player = readLine().replace(/\s+$/g, '').split(' ').map(playerTemp => parseInt(playerTemp, 10));

    const result = climbingLeaderboard(ranked, player);

    ws.write(result.join('\n') + '\n');

    ws.end();
}

```

---

[View on HackerRank](https://www.hackerrank.com/challenges/climbing-the-leaderboard/problem)