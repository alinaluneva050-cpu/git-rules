echo "## A2. rebase, cherry-pick и amend, чтобы пересоздать историю" > rebase.md
echo "#### Нельзя переписать историю — можно создать новую" >> rebase.md
echo "- \`git commit --amend --no-edit\` — заменить последний коммит ветки на отредактированный с дополнительными изменениями без изменения сообщения" >> rebase.md
echo "- \`git rebase <upstream>\` — применить все коммиты от общего родителя до текущего к \`<upstream>\`" >> rebase.md
echo "- \`git rebase -i <upstream>\` — применить заново все коммиты, указав действие с каждым коммитом" >> rebase.md
echo "- \`git rebase --continue\` — продолжить rebase после разрешения конфликтов" >> rebase.md
echo "- \`git rebase --abort\` — отменить rabase" >> rebase.md
echo "- \`git cherry-pick <commit>\` — применить указанный коммит к HEAD" >> rebase.md