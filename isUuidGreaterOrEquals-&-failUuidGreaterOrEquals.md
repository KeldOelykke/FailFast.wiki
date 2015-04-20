[UuidGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/uuids/UuidGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		UUID valueA = new UUID(0, 125);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidGreaterOrEquals(this, valueA, valueB))
			{
				failer.failUuidGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		UUID valueA = new UUID(124, 0);
		UUID valueB = new UUID(0, 124);
		try
		{
			if(checker.isUuidGreaterOrEquals(this, valueA, valueB))
			{
				failer.failUuidGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		UUID valueA = UUID.randomUUID();
		UUID valueB = UUID.fromString(valueA.toString());
		try
		{
			if(checker.isUuidGreaterOrEquals(this, valueA, valueB))
			{
				failer.failUuidGreaterOrEquals(this, "valueA", "valueB");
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
		UUID valueA = new UUID(0, 125);
		UUID valueB = new UUID(0, 125);
		try
		{
			if(checker.isUuidGreaterOrEquals(this, valueA, valueB))
			{
				failer.failUuidGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		UUID valueA = new UUID(0, 122);
		UUID valueB = new UUID(0, 123);
		if(checker.isUuidGreaterOrEquals(this, valueA, valueB))
		{
			failer.failUuidGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*UuidGreaterOrEqualsTest.testComparableEqualsFailNoMessage: UUID 'valueA'(ae931412-9a34-4f37-8a80-6bdc4f76e170) is greater than or equal to UUID 'valueB'(ae931412-9a34-4f37-8a80-6bdc4f76e170).*

*UuidGreaterOrEqualsTest.testComparableGreaterFailMessage: UUID 'valueA'(00000000-0000-007c-0000-000000000000) is greater than or equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007c). Extra info goes here.*

*UuidGreaterOrEqualsTest.testComparableEqualsFailMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007d) is greater than or equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007d). Extra info goes here.*

*UuidGreaterOrEqualsTest.testComparableGreaterFailNoMessage: UUID 'valueA'(00000000-0000-0000-0000-00000000007d) is greater than or equal to UUID 'valueB'(00000000-0000-0000-0000-00000000007c).*
