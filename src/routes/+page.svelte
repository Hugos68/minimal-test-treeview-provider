<script lang="ts">
    import {FileIcon, FolderIcon, LoaderIcon} from '@lucide/svelte';
    import {
        TreeView,
        createTreeViewCollection,
        type TreeViewRootProps,
        useTreeView
    } from '@skeletonlabs/skeleton-svelte';

    interface Node {
        id: string;
        name: string;
        children?: Node[];
        childrenCount?: number;
    }

    let collection = $state(
        createTreeViewCollection<Node>({
            nodeToValue: (node) => node.id,
            nodeToString: (node) => node.name,

            rootNode: {
                id: 'root',
                name: '',
                children: [
                    {
                        id: 'id_1',
                        name: 'id_1',
                        childrenCount: 1,
                        children: []
                    }
                ],
            },
        }),
    );
    const db: Record<string, Node[]> = {
        'id_1': [
            {
                id: 'id_2',
                name: 'id_2',
                childrenCount: 1,
                children: []
            }
        ],
        'id_2': [
            {
                id: 'id_3',
                name: 'id_3',
                children: []
            }
        ]
    }
    const loadChildren: TreeViewRootProps['loadChildren'] = async ({valuePath, node, signal}) => {
        await new Promise((resolve) => setTimeout(resolve, 1000));
        return db[node.id] ?? [];
    };

    const onLoadChildrenComplete: TreeViewRootProps['onLoadChildrenComplete'] = (details) => {
        collection = details.collection;
    };
    let id = $props.id();
    let treeView = useTreeView({
        id: id,
        collection: collection,
        loadChildren: loadChildren,
        onLoadChildrenComplete: onLoadChildrenComplete,
    })
</script>

<TreeView.Provider value={treeView}>
    <TreeView.Label>File System</TreeView.Label>
    <TreeView.Tree>
        {#each collection.rootNode.children || [] as node, index (node)}
            {@render treeNode(node, [index])}
        {/each}
    </TreeView.Tree>
</TreeView.Provider>

{#snippet treeNode(node: Node, indexPath: number[])}
    <TreeView.NodeProvider value={{ node, indexPath }}>
        {#if node.children || node.childrenCount}
            <TreeView.Branch>
                <TreeView.BranchControl>
                    <TreeView.BranchIndicator class="data-loading:hidden"/>
                    <TreeView.BranchIndicator class="hidden data-loading:inline animate-spin">
                        <LoaderIcon class="size-4"/>
                    </TreeView.BranchIndicator>
                    <TreeView.BranchText>
                        <FolderIcon class="size-4"/>
                        {node.name}
                    </TreeView.BranchText>
                </TreeView.BranchControl>
                <TreeView.BranchContent>
                    <TreeView.BranchIndentGuide/>
                    {#each node.children ?? [] as childNode, childIndex (childNode)}
                        {@render treeNode(childNode, [...indexPath, childIndex])}
                    {/each}
                </TreeView.BranchContent>
            </TreeView.Branch>
        {:else}
            <TreeView.Item>
                <FileIcon class="size-4"/>
                {node.name}
            </TreeView.Item>
        {/if}
    </TreeView.NodeProvider>
{/snippet}