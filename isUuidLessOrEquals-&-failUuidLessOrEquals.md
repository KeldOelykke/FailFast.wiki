[UuidLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = new UUID(123, 0);
		try
		{
			if(checker.isUuidLessOrEquals(this, valueA, valueB))
			{
				failer.failUuidLessOrEquals(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		UUID valueA = new UUID(0, 123);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidLessOrEquals(this, valueA, valueB))
			{
				failer.failUuidLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		UUID valueA = new UUID(0, 124);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidLessOrEquals(this, valueA, valueB))
			{
				failer.failUuidLessOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		UUID valueA = UUID.randomUUID();
		UUID valueB = UUID.fromString(valueA.toString());
		try
		{
			if(checker.isUuidLessOrEquals(this, valueA, valueB))
			{
				failer.failUuidLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessOrEqualsNoFail() {
		UUID valueA = new UUID(0, 124);
		UUID valueB = new UUID(0, 123);
		if(checker.isUuidLessOrEquals(this, valueA, valueB))
		{
			failer.failUuidLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidLessOrEqualsTest.testComparableEqualsFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007c) is less than or equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007c).*

*UuidLessOrEqualsTest.testComparableLessFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is less than or equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007c). Extra info goes here.*

*UuidLessOrEqualsTest.testComparableEqualsFailMessage: UUID 'valueA'(225da28f-0ab1-4ce4-be3f-d202d939e941) is less than or equal to UUID 'valueB'(225da28f-0ab1-4ce4-be3f-d202d939e941). Extra info goes here.*

*UuidLessOrEqualsTest.testComparableLessFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007b) is less than or equal to UUID 'valueB'(00000000-0000-007b-0000-000000000000).*
