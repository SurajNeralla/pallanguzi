import { useState, useCallback } from 'react';
import { Card } from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { Badge } from '@/components/ui/badge';
import { RotateCcw, Trophy, User } from 'lucide-react';
import { toast } from 'sonner';

type Player = 1 | 2;
type GameState = 'playing' | 'ended';

interface PallanguzliGameProps {}

const PallanguzliGame = ({}: PallanguzliGameProps) => {
  // Initial board: 7 pits per player, each with 5 stones, plus 2 stores (houses)
  const [board, setBoard] = useState<number[]>([
    5, 5, 5, 5, 5, 5, 5, // Player 1's pits (bottom row)
    0, // Player 1's store (right side)
    5, 5, 5, 5, 5, 5, 5, // Player 2's pits (top row, reversed for display)
    0  // Player 2's store (left side)
  ]);
  
  const [currentPlayer, setCurrentPlayer] = useState<Player>(1);
  const [gameState, setGameState] = useState<GameState>('playing');
  const [winner, setWinner] = useState<Player | null>(null);
  const [lastMove, setLastMove] = useState<string>('');

  const player1Pits = [0, 1, 2, 3, 4, 5, 6];
  const player2Pits = [8, 9, 10, 11, 12, 13, 14];
  const player1Store = 7;
  const player2Store = 15;

  const checkGameEnd = useCallback((newBoard: number[]) => {
    const player1Empty = player1Pits.every(pit => newBoard[pit] === 0);
    const player2Empty = player2Pits.every(pit => newBoard[pit] === 0);
    
    if (player1Empty || player2Empty) {
      // Collect remaining stones
      const finalBoard = [...newBoard];
      
      // Give remaining stones to respective players
      player1Pits.forEach(pit => {
        finalBoard[player1Store] += finalBoard[pit];
        finalBoard[pit] = 0;
      });
      
      player2Pits.forEach(pit => {
        finalBoard[player2Store] += finalBoard[pit];
        finalBoard[pit] = 0;
      });
      
      setBoard(finalBoard);
      
      const player1Score = finalBoard[player1Store];
      const player2Score = finalBoard[player2Store];
      
      if (player1Score > player2Score) {
        setWinner(1);
        toast("🎉 Player 1 Wins!", { description: `Final Score: ${player1Score} - ${player2Score}` });
      } else if (player2Score > player1Score) {
        setWinner(2);
        toast("🎉 Player 2 Wins!", { description: `Final Score: ${player2Score} - ${player1Score}` });
      } else {
        toast("🤝 It's a tie!", { description: `Final Score: ${player1Score} - ${player2Score}` });
      }
      
      setGameState('ended');
      return true;
    }
    return false;
  }, []);

  const makeMove = useCallback((pitIndex: number) => {
    if (gameState === 'ended') return;
    
    // Validate move
    const isPlayer1Turn = currentPlayer === 1;
    const validPits = isPlayer1Turn ? player1Pits : player2Pits;
    
    if (!validPits.includes(pitIndex) || board[pitIndex] === 0) {
      toast("Invalid move! Choose a pit on your side with stones.");
      return;
    }

    const newBoard = [...board];
    const stones = newBoard[pitIndex];
    newBoard[pitIndex] = 0;
    
    let currentPit = pitIndex;
    let stonesInHand = stones;
    
    // Sow stones
    while (stonesInHand > 0) {
      currentPit = (currentPit + 1) % 16;
      
      // Skip opponent's store
      if ((isPlayer1Turn && currentPit === player2Store) || 
          (!isPlayer1Turn && currentPit === player1Store)) {
        continue;
      }
      
      newBoard[currentPit]++;
      stonesInHand--;
    }
    
    let extraTurn = false;
    
    // Check if last stone landed in own store
    if ((isPlayer1Turn && currentPit === player1Store) ||
        (!isPlayer1Turn && currentPit === player2Store)) {
      extraTurn = true;
      setLastMove(`Player ${currentPlayer} gets another turn!`);
    }
    
    // Check for capture
    if (!extraTurn && 
        ((isPlayer1Turn && player1Pits.includes(currentPit)) ||
         (!isPlayer1Turn && player2Pits.includes(currentPit))) &&
        newBoard[currentPit] === 1) {
      
      const oppositePit = 14 - currentPit;
      if (newBoard[oppositePit] > 0) {
        const capturedStones = newBoard[oppositePit] + newBoard[currentPit];
        newBoard[oppositePit] = 0;
        newBoard[currentPit] = 0;
        
        if (isPlayer1Turn) {
          newBoard[player1Store] += capturedStones;
        } else {
          newBoard[player2Store] += capturedStones;
        }
        
        setLastMove(`Player ${currentPlayer} captured ${capturedStones} stones!`);
        toast(`Capture! ${capturedStones} stones captured!`);
      }
    }
    
    setBoard(newBoard);
    
    if (!checkGameEnd(newBoard) && !extraTurn) {
      setCurrentPlayer(currentPlayer === 1 ? 2 : 1);
    }
  }, [board, currentPlayer, gameState, checkGameEnd]);

  const resetGame = () => {
    setBoard([5, 5, 5, 5, 5, 5, 5, 0, 5, 5, 5, 5, 5, 5, 5, 0]);
    setCurrentPlayer(1);
    setGameState('playing');
    setWinner(null);
    setLastMove('');
    toast("New game started!");
  };

  const renderPit = (index: number, isStore: boolean = false) => {
    const stones = board[index];
    const isClickable = !isStore && gameState === 'playing' && 
      ((currentPlayer === 1 && player1Pits.includes(index)) ||
       (currentPlayer === 2 && player2Pits.includes(index))) && stones > 0;

    return (
      <div
        key={index}
        className={`
          relative overflow-hidden transition-all duration-300 transform
          ${isStore 
            ? 'w-20 h-32 rounded-2xl bg-gradient-to-b from-gold/20 to-gold/40 border-4 border-gold shadow-2xl glow-effect backdrop-blur-sm' 
            : 'w-16 h-16 rounded-xl bg-gradient-to-br from-gold/10 to-gold/30 border-2 border-gold/50 shadow-lg hover:shadow-xl backdrop-blur-sm'
          }
          ${isClickable ? 'cursor-pointer hover:scale-110 hover:border-gold hover:glow-effect transition-all duration-300' : ''}
          ${isStore ? '' : 'pit-glow'}
        `}
        onClick={() => !isStore && isClickable && makeMove(index)}
      >
        {/* Pit interior shadow */}
        {!isStore && (
          <div className="absolute inset-1 rounded-lg bg-gradient-to-br from-gold/5 to-black/40" />
        )}
        
        {/* Stones */}
        <div className={`
          absolute inset-0 flex flex-wrap items-center justify-center gap-0.5 p-1
          ${isStore ? 'flex-col' : ''}
        `}>
          {Array.from({ length: Math.min(stones, isStore ? 20 : 12) }).map((_, i) => (
            <div
              key={i}
              className={`
                bg-gradient-to-br from-gold/80 to-gold rounded-full shadow-lg glow-effect stone-bounce
                ${isStore ? 'w-2 h-2' : stones > 8 ? 'w-1.5 h-1.5' : 'w-2 h-2'}
                ${isStore && i % 2 === 0 ? 'bg-gradient-to-br from-yellow-300 to-gold' : ''}
              `}
              style={{
                animationDelay: `${i * 100}ms`,
                animation: isClickable ? 'pulseGlow 2s infinite' : `stoneBounce 0.6s ease-out ${i * 100}ms`
              }}
            />
          ))}
        </div>
        
        {/* Stone count for stores or many stones */}
        {(isStore || stones > 12) && (
          <div className="absolute bottom-1 right-1 bg-gradient-to-br from-gold to-gold-dark text-black text-xs font-bold rounded-full w-6 h-6 flex items-center justify-center shadow-lg glow-effect pulse-glow">
            {stones}
          </div>
        )}
      </div>
    );
  };

  return (
    <div className="min-h-screen animated-gradient p-4 relative overflow-hidden">
      {/* Floating particles */}
      <div className="absolute inset-0 pointer-events-none">
        {Array.from({ length: 20 }).map((_, i) => (
          <div
            key={i}
            className="absolute w-2 h-2 bg-gold/30 rounded-full floating"
            style={{
              left: `${Math.random() * 100}%`,
              top: `${Math.random() * 100}%`,
              animationDelay: `${Math.random() * 3}s`,
              animationDuration: `${3 + Math.random() * 2}s`
            }}
          />
        ))}
      </div>
      <div className="max-w-4xl mx-auto relative z-10">
        {/* Header */}
        <div className="text-center mb-8">
          <h1 className="text-6xl font-bold bg-gradient-to-r from-gold via-yellow-300 to-gold bg-clip-text text-transparent mb-2 glow-effect floating">
            Pallanguzhi
          </h1>
          <p className="text-white/80 text-lg font-medium">Traditional South Indian Strategy Game</p>
        </div>

        {/* Game Status */}
        <Card className="mb-6 p-6 bg-black/40 backdrop-blur-lg border-gold/50 border-2 glow-effect">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-4">
              <Badge variant={currentPlayer === 1 ? "default" : "secondary"} className="px-4 py-2">
                <User className="w-4 h-4 mr-2" />
                Player 1: {board[player1Store]} stones
              </Badge>
              <Badge variant={currentPlayer === 2 ? "default" : "secondary"} className="px-4 py-2">
                <User className="w-4 h-4 mr-2" />
                Player 2: {board[player2Store]} stones
              </Badge>
              {winner && (
                <Badge variant="default" className="px-4 py-2 bg-gradient-to-r from-gold to-gold-dark">
                  <Trophy className="w-4 h-4 mr-2" />
                  Winner: Player {winner}
                </Badge>
              )}
            </div>
            <Button onClick={resetGame} variant="outline" className="gap-2">
              <RotateCcw className="w-4 h-4" />
              New Game
            </Button>
          </div>
          
          {gameState === 'playing' && (
            <div className="mt-4 text-center">
              <p className="text-lg font-semibold text-primary">
                Player {currentPlayer}'s Turn
              </p>
              {lastMove && (
                <p className="text-sm text-muted-foreground mt-1">{lastMove}</p>
              )}
            </div>
          )}
        </Card>

        {/* Game Board */}
        <Card className="p-8 bg-black/50 backdrop-blur-xl border-4 border-gold/60 shadow-2xl glow-effect relative overflow-hidden">
          {/* Board glow effect */}
          <div className="absolute inset-0 bg-gradient-to-br from-gold/10 to-transparent pointer-events-none" />
          <div className="relative z-10">
            {/* Player 2's side (top) */}
            <div className="flex items-center justify-center gap-4 mb-8">
              {/* Player 2's store */}
              <div className="flex flex-col items-center">
                <div className="text-sm font-semibold text-muted-foreground mb-2">Player 2</div>
                {renderPit(player2Store, true)}
              </div>
              
              {/* Player 2's pits (reversed order for display) */}
              <div className="flex gap-3">
                {[...player2Pits].reverse().map(pitIndex => renderPit(pitIndex))}
              </div>
              
              {/* Spacer */}
              <div className="w-20" />
            </div>

            {/* Center decoration */}
            <div className="flex justify-center mb-8">
              <div className="w-32 h-1 bg-gradient-to-r from-transparent via-gold to-transparent rounded-full pulse-glow" />
              <div className="absolute w-6 h-6 bg-gold rounded-full pulse-glow transform -translate-x-1/2" style={{ left: '50%' }} />
            </div>

            {/* Player 1's side (bottom) */}
            <div className="flex items-center justify-center gap-4">
              {/* Spacer */}
              <div className="w-20" />
              
              {/* Player 1's pits */}
              <div className="flex gap-3">
                {player1Pits.map(pitIndex => renderPit(pitIndex))}
              </div>
              
              {/* Player 1's store */}
              <div className="flex flex-col items-center">
                <div className="text-sm font-semibold text-muted-foreground mb-2">Player 1</div>
                {renderPit(player1Store, true)}
              </div>
            </div>
          </div>
        </Card>

        {/* Game Rules */}
        <Card className="mt-6 p-6 bg-black/40 backdrop-blur-lg border-gold/30">
          <h3 className="text-lg font-semibold mb-4 text-gold">How to Play</h3>
          <div className="grid md:grid-cols-2 gap-4 text-sm text-white/70">
            <div>
              <p className="mb-2">• Click on any of your pits that contain stones</p>
              <p className="mb-2">• Stones are distributed counter-clockwise</p>
              <p className="mb-2">• If your last stone lands in your store, play again</p>
            </div>
            <div>
              <p className="mb-2">• Capture stones when landing in an empty pit opposite stones</p>
              <p className="mb-2">• Game ends when one side is empty</p>
              <p className="mb-2">• Player with most stones wins!</p>
            </div>
          </div>
        </Card>
      </div>
    </div>
  );
};

export default PallanguzliGame;
