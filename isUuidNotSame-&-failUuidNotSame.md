[UuidNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		UUID referenceA = null;
		UUID referenceB = UUID.randomUUID();
		try
		{
			if(checker.isUuidNotSame(this, referenceA, referenceB))
			{
				failer.failUuidNotSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailMessage() {
		UUID referenceA = new UUID(1,2);
		UUID referenceB = new UUID(1,2);
		try
		{
			if(checker.isUuidNotSame(this, referenceA, referenceB))
			{
				failer.failUuidNotSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectNotSameNoFail() {
		UUID referenceA = UUID.randomUUID();
		UUID referenceB = referenceA;
		if(checker.isUuidNotSame(this, referenceA, referenceB))
		{
			failer.failUuidNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidNotSameTest.testObjectNotSameFailMessage: UUID 'referenceA'(00000000-0000-0001-0000-000000000002) is NOT same as UUID 'referenceB'(00000000-0000-0001-0000-000000000002). Extra info goes here.*

*UuidNotSameTest.testObjectNotSameFailNoMessage: UUID 'referenceA'(null) is NOT same as UUID 'referenceB'(ed965c36-045d-491f-b6a1-c2da31f7d832).*
