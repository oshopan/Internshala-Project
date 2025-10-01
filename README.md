# Internshala-Project
📋 Project Overview This is a mini-project developed as part of the Internshala C/C++ Programming Training to demonstrate practical application of programming fundamentals and object-oriented concepts. The application simulates a complete cricket match with realistic gameplay, scoring system, and detailed statistics.
#include <iostream>
#include <string>
#include <cstdlib>
#include <ctime>
#include <vector>
#include <iomanip>

using namespace std;

// Player class to store player information
class Player {
private:
    string name;
    int runs;
    int ballsFaced;
    int fours;
    int sixes;
    bool isOut;

public:
    Player(string n = "") : name(n), runs(0), ballsFaced(0), fours(0), sixes(0), isOut(false) {}
    
    void setName(string n) { name = n; }
    string getName() const { return name; }
    int getRuns() const { return runs; }
    int getBallsFaced() const { return ballsFaced; }
    int getFours() const { return fours; }
    int getSixes() const { return sixes; }
    bool getIsOut() const { return isOut; }
    
    void addRuns(int r) {
        runs += r;
        ballsFaced++;
        if (r == 4) fours++;
        if (r == 6) sixes++;
    }
    
    void setOut() { isOut = true; }
    
    double getStrikeRate() const {
        if (ballsFaced == 0) return 0.0;
        return (runs * 100.0) / ballsFaced;
    }
};

// Team class to manage team details
class Team {
private:
    string teamName;
    vector<Player> players;
    int totalRuns;
    int wickets;
    int ballsBowled;
    int extras;

public:
    Team(string name, int numPlayers) : teamName(name), totalRuns(0), wickets(0), ballsBowled(0), extras(0) {
        players.resize(numPlayers);
    }
    
    void setPlayerName(int index, string name) {
        if (index >= 0 && index < players.size()) {
            players[index].setName(name);
        }
    }
    
    Player& getPlayer(int index) { return players[index]; }
    string getTeamName() const { return teamName; }
    int getTotalRuns() const { return totalRuns; }
    int getWickets() const { return wickets; }
    int getBallsBowled() const { return ballsBowled; }
    int getExtras() const { return extras; }
    
    void addRuns(int runs) { totalRuns += runs; }
    void addWicket() { wickets++; }
    void addBall() { ballsBowled++; }
    void addExtras(int e) { extras += e; totalRuns += e; }
    
    double getRunRate() const {
        if (ballsBowled == 0) return 0.0;
        return (totalRuns * 6.0) / ballsBowled;
    }
    
    int getOvers() const { return ballsBowled / 6; }
    int getBalls() const { return ballsBowled % 6; }
    
    void displayScorecard() const {
        cout << "\n========================================\n";
        cout << "      " << teamName << " SCORECARD\n";
        cout << "========================================\n";
        cout << left << setw(15) << "Player" 
             << setw(8) << "Runs" 
             << setw(8) << "Balls" 
             << setw(8) << "4s" 
             << setw(8) << "6s" 
             << setw(10) << "SR" << "\n";
        cout << "----------------------------------------\n";
        
        for (const auto& player : players) {
            if (player.getBallsFaced() > 0 || player.getIsOut()) {
                cout << left << setw(15) << player.getName()
                     << setw(8) << player.getRuns()
                     << setw(8) << player.getBallsFaced()
                     << setw(8) << player.getFours()
                     << setw(8) << player.getSixes()
                     << setw(10) << fixed << setprecision(2) << player.getStrikeRate();
                if (player.getIsOut()) cout << " *";
                cout << "\n";
            }
        }
        
        cout << "========================================\n";
        cout << "Total: " << totalRuns << "/" << wickets 
             << " (" << getOvers() << "." << getBalls() << " overs)\n";
        cout << "Extras: " << extras << " | Run Rate: " 
             << fixed << setprecision(2) << getRunRate() << "\n";
        cout << "========================================\n";
    }
};

// Cricket Game class
class CricketGame {
private:
    Team* battingTeam;
    Team* bowlingTeam;
    int totalOvers;
    int currentBatsman;
    int targetScore;
    bool isSecondInnings;

public:
    CricketGame(Team* team1, Team* team2, int overs) 
        : battingTeam(team1), bowlingTeam(team2), totalOvers(overs), 
          currentBatsman(0), targetScore(0), isSecondInnings(false) {}
    
    void playInnings() {
        cout << "\n" << battingTeam->getTeamName() << " is batting!\n";
        cout << "Target: " << (isSecondInnings ? to_string(targetScore) : "N/A") << "\n\n";
        
        while (battingTeam->getBallsBowled() < totalOvers * 6 && 
               battingTeam->getWickets() < 10) {
            
            if (isSecondInnings && battingTeam->getTotalRuns() >= targetScore) {
                cout << "\n*** TARGET ACHIEVED! ***\n";
                break;
            }
            
            cout << "\nPress Enter to bowl next ball...";
            cin.ignore();
            
            int outcome = generateBallOutcome();
            processBall(outcome);
            displayCurrentScore();
            
            if (battingTeam->getBallsBowled() % 6 == 0) {
                cout << "\n--- Over " << battingTeam->getOvers() << " completed ---\n";
            }
        }
        
        battingTeam->displayScorecard();
        
        if (!isSecondInnings) {
            targetScore = battingTeam->getTotalRuns() + 1;
            isSecondInnings = true;
        }
    }
    
    int generateBallOutcome() {
        int random = rand() % 100;
        
        if (random < 10) return -1;      // Wicket (10%)
        else if (random < 15) return 0;  // Dot ball (5%)
        else if (random < 40) return 1;  // 1 run (25%)
        else if (random < 60) return 2;  // 2 runs (20%)
        else if (random < 75) return 3;  // 3 runs (15%)
        else if (random < 88) return 4;  // 4 runs (13%)
        else if (random < 95) return 6;  // 6 runs (7%)
        else return 7;                   // Wide/No ball (5%)
    }
    
    void processBall(int outcome) {
        Player& batsman = battingTeam->getPlayer(currentBatsman);
        
        if (outcome == -1) {
            // Wicket
            cout << "\n*** WICKET! " << batsman.getName() << " is OUT! ***\n";
            batsman.setOut();
            battingTeam->addWicket();
            battingTeam->addBall();
            currentBatsman++;
        }
        else if (outcome == 7) {
            // Wide or No ball (extra)
            cout << "\nWIDE/NO BALL! 1 extra run\n";
            battingTeam->addExtras(1);
            // Don't add to balls bowled for extras
        }
        else {
            // Normal delivery
            cout << "\n" << batsman.getName() << " scores " << outcome << " run(s)";
            if (outcome == 4) cout << " - FOUR!";
            if (outcome == 6) cout << " - SIX!";
            cout << "\n";
            
            batsman.addRuns(outcome);
            battingTeam->addRuns(outcome);
            battingTeam->addBall();
        }
    }
    
    void displayCurrentScore() const {
        cout << "\nCurrent Score: " << battingTeam->getTotalRuns() << "/" 
             << battingTeam->getWickets() << " (" 
             << battingTeam->getOvers() << "." << battingTeam->getBalls() << ")\n";
        
        if (isSecondInnings) {
            int required = targetScore - battingTeam->getTotalRuns();
            int ballsLeft = (totalOvers * 6) - battingTeam->getBallsBowled();
            cout << "Need " << required << " runs from " << ballsLeft << " balls\n";
        }
    }
    
    void swapInnings() {
        Team* temp = battingTeam;
        battingTeam = bowlingTeam;
        bowlingTeam = temp;
        currentBatsman = 0;
    }
    
    void announceWinner() {
        cout << "\n\n";
        cout << "******************************************\n";
        cout << "*          MATCH RESULT                  *\n";
        cout << "******************************************\n\n";
        
        Team* team1 = (isSecondInnings) ? bowlingTeam : battingTeam;
        Team* team2 = (isSecondInnings) ? battingTeam : bowlingTeam;
        
        cout << team1->getTeamName() << ": " << team1->getTotalRuns() 
             << "/" << team1->getWickets() << "\n";
        cout << team2->getTeamName() << ": " << team2->getTotalRuns() 
             << "/" << team2->getWickets() << "\n\n";
        
        if (team2->getTotalRuns() >= targetScore) {
            cout << "*** " << team2->getTeamName() << " WON by " 
                 << (10 - team2->getWickets()) << " wickets! ***\n";
        } else if (team2->getTotalRuns() == team1->getTotalRuns()) {
            cout << "*** MATCH TIED! ***\n";
        } else {
            cout << "*** " << team1->getTeamName() << " WON by " 
                 << (team1->getTotalRuns() - team2->getTotalRuns()) << " runs! ***\n";
        }
        
        cout << "******************************************\n";
    }
};

int main() {
    srand(time(0));
    
    cout << "==========================================\n";
    cout << "     WELCOME TO CRICKET GAME 2025        \n";
    cout << "==========================================\n\n";
    
    string team1Name, team2Name;
    int overs, numPlayers;
    
    cout << "Enter Team 1 name: ";
    getline(cin, team1Name);
    
    cout << "Enter Team 2 name: ";
    getline(cin, team2Name);
    
    cout << "Enter number of overs (5-20): ";
    cin >> overs;
    
    cout << "Enter number of players per team (5-11): ";
    cin >> numPlayers;
    cin.ignore();
    
    Team team1(team1Name, numPlayers);
    Team team2(team2Name, numPlayers);
    
    // Get player names
    cout << "\n--- Enter " << team1Name << " players ---\n";
    for (int i = 0; i < numPlayers; i++) {
        string name;
        cout << "Player " << (i + 1) << ": ";
        getline(cin, name);
        team1.setPlayerName(i, name);
    }
    
    cout << "\n--- Enter " << team2Name << " players ---\n";
    for (int i = 0; i < numPlayers; i++) {
        string name;
        cout << "Player " << (i + 1) << ": ";
        getline(cin, name);
        team2.setPlayerName(i, name);
    }
    
    // Toss
    cout << "\n--- TOSS ---\n";
    cout << "Press Enter to toss...";
    cin.ignore();
    
    bool team1Bats = (rand() % 2 == 0);
    
    if (team1Bats) {
        cout << team1Name << " won the toss and will bat first!\n";
        CricketGame game(&team1, &team2, overs);
        game.playInnings();
        game.swapInnings();
        game.playInnings();
        game.announceWinner();
    } else {
        cout << team2Name << " won the toss and will bat first!\n";
        CricketGame game(&team2, &team1, overs);
        game.playInnings();
        game.swapInnings();
        game.playInnings();
        game.announceWinner();
    }
    
    cout << "\n\nThank you for playing!\n";
    
    return 0;
}
