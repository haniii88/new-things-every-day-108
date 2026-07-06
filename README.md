/* New Things Every Day — Day 108 */
/* Sorts a list of scores and prints a leaderboard */

function dailyLog108() {
    const scores = [
        { name: "Alice", score: 84 },
        { name: "Bob", score: 97 },
        { name: "Charlie", score: 91 },
        { name: "Diana", score: 88 }
    ];

    const leaderboard = [...scores].sort((a, b) => b.score - a.score);

    console.log({
        day: 108,
        timestamp: new Date().toISOString(),
        topPerformer: leaderboard[0],
        leaderboard
    });
}

dailyLog108();
