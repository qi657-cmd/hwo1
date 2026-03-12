1.src/
def solve_n_queens(n: int) -> list[list[str]]:
    """
    求解 N 皇后问题，返回所有合法的棋盘布局
    :param n: 棋盘大小（皇后数量）
    :return: 所有合法布局，每个布局是一个字符串列表，代表一行棋盘
    """
    result = []
    board = [['.' for _ in range(n)] for _ in range(n)]
    
    def is_valid(row: int, col: int) -> bool:
        # 检查列
        for i in range(row):
            if board[i][col] == 'Q':
                return False
        # 检查左上对角线
        i, j = row - 1, col - 1
        while i >= 0 and j >= 0:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j -= 1
        # 检查右上对角线
        i, j = row - 1, col + 1
        while i >= 0 and j < n:
            if board[i][j] == 'Q':
                return False
            i -= 1
            j += 1
        return True
    
    def backtrack(row: int) -> None:
        if row == n:
            # 转换为字符串格式
            result.append([''.join(row) for row in board])
            return
        for col in range(n):
            if is_valid(row, col):
                board[row][col] = 'Q'
                backtrack(row + 1)
                board[row][col] = '.'
    
    backtrack(0)
    return result
2.tests/
if __name__ == "__main__":
    # 测试 4 皇后和 8 皇后
    print("4 皇后解的数量：", len(solve_n_queens(4)))
    print("8 皇后解的数量：", len(solve_n_queens(8))

import pytest
from src.queens import solve_n_queens

def test_4_queens():
    solutions = solve_n_queens(4)
    assert len(solutions) == 2, "4 皇后问题应有 2 个解"

def test_8_queens():
    solutions = solve_n_queens(8)
    assert len(solutions) == 92, "8 皇后问题应有 92 个解"

if __name__ == "__main__":
    pytest.main([__file__, "-v"])
3. 自主修复环节（引入 Bug 并修复）
 
步骤 1：引入 Bug
 
修改  is_valid  函数，故意遗漏列检查：
def is_valid(row: int, col: int) -> bool:
    # 故意注释掉列检查，引入 Bug
    # for i in range(row):
    #     if board[i][col] == 'Q':
    #         return False
    # 检查左上对角线
    i, j = row - 1, col - 1
    while i >= 0 and j >= 0:
        if board[i][j] == 'Q':
            return False
        i -= 1
        j -= 1
    # 检查右上对角线
    i, j = row - 1, col + 1
    while i >= 0 and j < n:
        if board[i][j] == 'Q':
            return False
        i -= 1
        j += 1
    return True
运行测试会发现  test_4_queens  失败，解的数量远大于 2。
 
步骤 2：AI 修复
 
向 AI 描述问题：
 
我的 N 皇后代码测试不通过，4 皇后的解数量远大于 2，错误日志显示  is_valid  函数没有正确检查同列冲突，请帮我定位并修复 Bug。
 
AI 会指出遗漏了列检查逻辑，并恢复被注释的代码。
4.实现思路
使用回溯法遍历所有可能的皇后放置位置，通过 `is_valid` 函数检查当前位置是否合法（无同列、同对角线冲突），找到所有合法布局。

## 运行方式
```bash
python src/queens.py
测试方式：
pytest tests/test_queens.py -v
