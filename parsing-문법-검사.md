## 문법 검사
```
토큰 타입과 문자열을 가지고 있는 dummy linked list 를 하나씩 탐색하며 검사함
(처음 노드인 T_NULL 은 뛰어 넘어야 함)
처음에 올 수 있는 타입은
	T_WORD
	T_INPUT_REDIR
	T_HERE_DOC
	T_OUTPUT_REDIR
	T_APPEND_REDIR
올 수 없는 타입은
	T_PIPE
```

## parser 가 해야 할 일
```
토큰화 된 데이터를 분석하여 문법이 맞는지 검사하며,
확인 된 노드들을 parsing linked list 에 넣는다.
parsing linked list 는 이후에 command program 을 실행하기 위해 사용하게 된다.
```

## Print parsing list
```
//print parsing list
#include <stdio.h>
static void 	print_parsing_list(t_parsing_list *l_parsing)
{
	t_simple_cmd	*head_cmd;
	t_redir_chunk	*head_redir;

	if (!l_parsing)
		return ;

	printf("\n\n*parsing list*\n\n");
	while (l_parsing)
	{
		// simple cmd
		if (l_parsing->l_simple_cmd)
		{
			head_cmd = l_parsing->l_simple_cmd;
			while (head_cmd)
			{
				printf("****simple cmd****\n");
				printf("simple cmd:		%s\n\n", head_cmd->str);
				head_cmd = head_cmd->next;
			}
		}
		// redirection
		if (l_parsing->redir_iter)
		{
			// redirection input
			head_redir = l_parsing->redir_iter->l_input;
			while (head_redir)
			{
				printf("****Input_redirection****\n");
				printf("redirection:		%s\n", head_redir->redir);
				printf("file_path:		%s\n\n", head_redir->file_name);
				head_redir = head_redir->next;
			}
			// redirection output
			head_redir = l_parsing->redir_iter->l_output;
			while (head_redir)
			{
				printf("****Output_redirection****\n");
				printf("redirection:		%s\n", head_redir->redir);
				printf("file_path:		%s\n\n", head_redir->file_name);
				head_redir = head_redir->next;
			}
		}
		if (l_parsing->next)
			printf("------------------ next -------------- \n\n");	
		l_parsing = l_parsing->next;
	}
}
```